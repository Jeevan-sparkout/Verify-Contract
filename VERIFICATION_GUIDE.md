# Manual Contract Verification Guide (via Etherscan API)

## The Problem
When compiling Solidity contracts with the `viaIR: true` optimizer setting in Hardhat, the resulting bytecode is highly sensitive to the *exact* set of files provided to the compiler. 

The standard `hardhat-verify` plugin attempts to "minimize" the verification input by only sending the target contract file and its direct dependencies to Etherscan. Because this file list differs from the full project compilation (which compiles all files together), the optimizer generates slightly different bytecode. This results in a verification failure: `Bytecode does not match the deployed contract`.

## The Solution
To fix this, we must bypass the minimization done by `hardhat-verify`. Instead, we manually extract the exact `Standard JSON Input` that Hardhat used during the full compilation from the `artifacts/build-info` directory, and submit it directly to the Etherscan API.

---

## Step-by-Step Guide

### Step 1: Clean and Compile
Ensure your project is cleanly compiled so the `build-info` artifacts are freshly generated.
```bash
npx hardhat clean
npx hardhat compile
```

### Step 2: Extract the Standard JSON Input
Hardhat stores the exact compilation input and output in `artifacts/build-info/<hash>.json`. We need to extract the `input` object from this file and save it as a standalone JSON file.

You can use the provided `extract_standard_input.js` script in the root of the project.
```javascript
// extract_standard_input.js
const fs = require('fs');
const path = require('path');

const buildInfoDir = path.join(__dirname, 'artifacts', 'build-info');
const files = fs.readdirSync(buildInfoDir);

if (files.length === 0) {
    console.error("No build-info files found. Run 'npx hardhat compile' first.");
    process.exit(1);
}

// Read the first build-info file
const buildInfoPath = path.join(buildInfoDir, files[0]);
const buildInfo = JSON.parse(fs.readFileSync(buildInfoPath, 'utf8'));

const standardInput = buildInfo.input;

fs.writeFileSync('standard_input.json', JSON.stringify(standardInput, null, 2));
console.log("Successfully extracted standard_input.json");
```
Run it:
```bash
node extract_standard_input.js
```

### Step 3: Submit to Etherscan API
With the exact standard input saved as `standard_input.json`, use the Etherscan API to submit the verification request. 

Update the `verify_etherscan_api.js` script with the target contract's details:
*   `CONTRACT_ADDRESS`: The deployed address of the **implementation** contract (not the proxy).
*   `CONTRACT_NAME`: The fully qualified name (e.g., `contracts/rwa/DividendDistribution.sol:DividendDistribution`).
*   `COMPILER_VERSION`: The exact compiler version string (e.g., `v0.8.17+commit.8df45f5f`). It must match your `hardhat.config.js`.

```javascript
// verify_etherscan_api.js
require('dotenv').config();
const fs = require('fs');
const axios = require('axios');

async function main() {
    const CONTRACT_ADDRESS = "0xYourImplementationAddressHere"; 
    const CONTRACT_NAME = "contracts/rwa/DividendDistribution.sol:DividendDistribution";
    const COMPILER_VERSION = "v0.8.17+commit.8df45f5f"; 

    const standardInputStr = fs.readFileSync('standard_input.json', 'utf8');

    const data = new URLSearchParams();
    // Use the appropriate Chain ID (11155111 = Sepolia, 1 = Mainnet)
    data.append('chainId', '11155111'); 
    data.append('module', 'contract');
    data.append('action', 'verifysourcecode');
    data.append('contractaddress', CONTRACT_ADDRESS);
    // SourceCode must be the stringified Standard JSON Input
    data.append('sourceCode', standardInputStr);
    // Codeformat 1 = Standard JSON Input
    data.append('codeformat', '1');
    data.append('contractname', CONTRACT_NAME);
    data.append('compilerversion', COMPILER_VERSION);
    data.append('apikey', process.env.ETHERSCAN_API_KEY);

    try {
        console.log("Submitting verification request to Etherscan...");
        // Use api-sepolia.etherscan.io for Sepolia, api.etherscan.io for Mainnet
        const response = await axios.post('https://api-sepolia.etherscan.io/api', data, {
            headers: { 'Content-Type': 'application/x-www-form-urlencoded' }
        });

        console.log("Response:", response.data);

        if (response.data.status === "1") {
            const guid = response.data.result;
            console.log(`\nVerification submitted successfully! GUID: ${guid}`);
            console.log(`Check status using the GUID endpoint or wait a few seconds and check the Etherscan page.`);
        } else {
            console.error("\nVerification failed:", response.data.result);
        }
    } catch (error) {
        console.error("Error submitting request:", error.message);
        if (error.response) console.error(error.response.data);
    }
}

main();
```

### Step 4: Run the Verification
```bash
node verify_etherscan_api.js
```
The script will output a GUID if successful. Within 15-30 seconds, the contract should appear as Verified on Etherscan.
