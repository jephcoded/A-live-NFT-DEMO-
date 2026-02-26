# NFT Live Demo Page (React + Vite + MetaMask)

Created by **jephcoded**.

This project includes:
- A portfolio-ready NFT demo UI
- MetaMask wallet connect/disconnect (direct `window.ethereum`)
- Chain switch (Mainnet + Sepolia)
- Real Sepolia mint flow on a simple ERC-721 contract
- Token inspector with live metadata + image preview from tokenURI/IPFS
- IPFS metadata creation/upload workflow

## 1) Run the mini-page

```bash
npm install
npm run dev
```

Open the local URL from Vite and connect MetaMask.

Optional: set default contract address for the page.

```bash
cp .env.example .env
```

Then set:

```text
VITE_NFT_CONTRACT=0xYourSepoliaContractAddress
```

Restart `npm run dev` after changing `.env`.

## 2) Create NFT metadata (JSON)

Example file is in `metadata/example/0.json`.

Required fields typically used by marketplaces:
- `name`
- `description`
- `image` (usually `ipfs://...`)
- `attributes` (array of traits)

If your image CID is `bafybeifhtxxhw5qjaafvt6yavh5qltlgtaad5mshmbfftr6ogiugnhjk3u`, set:

```json
"image": "ipfs://bafybeifhtxxhw5qjaafvt6yavh5qltlgtaad5mshmbfftr6ogiugnhjk3u"
```

## 3) Upload metadata to IPFS (Pinata)

1. Create a Pinata JWT token
2. Put it in `.env` (copy from `.env.example`)
3. Run:

```bash
node scripts/uploadMetadataToPinata.mjs metadata/example/0.json
```

You’ll get a CID, then your metadata URI becomes:

```text
ipfs://<YOUR_METADATA_CID>
```

## 4) Simple ERC-721 contract

Contract file: `contracts/SimpleNFT.sol`

### Quick deploy with Remix

1. Open Remix IDE
2. Create `SimpleNFT.sol` and paste code
3. Use compiler `0.8.24`
4. In Deploy tab, pass constructor arg `baseTokenUri` like:

```text
ipfs://<YOUR_METADATA_FOLDER_CID>/
```

5. Deploy with MetaMask

### Mint

Call `mintTo(<wallet_address>)` as contract owner.

Token URI resolves as:

```text
ipfs://<YOUR_METADATA_FOLDER_CID>/<tokenId>
```

So for token `0`, file should be available as `.../0` or your platform should map `0` to `0.json`.

## 5) Optional recommended structure

- Image files on IPFS folder CID: `ipfs://<IMAGE_CID>/0.png`
- Metadata files on IPFS folder CID: `ipfs://<META_CID>/0.json`
- Set contract base URI to `ipfs://<META_CID>/`

If your marketplace needs explicit `.json`, keep that in mind in URI handling.

## 6) Deploy as a live demo

### Vercel (quickest)

```bash
npm install -g vercel
vercel
```

For production deploy:

```bash
vercel --prod
```

### Netlify

```bash
npm run build
```

Upload the generated `dist` folder to Netlify.

Build settings:
- Build command: `npm run build`
- Publish directory: `dist`

Environment variable on host:
- `VITE_NFT_CONTRACT=0xYourSepoliaContractAddress`

## 7) Interview-ready demo flow

1. Open your live URL and connect MetaMask.
2. Switch to Sepolia from the page controls.
3. Mint an NFT to your wallet and open transaction on Etherscan.
4. Enter a token ID in **Inspect Token**.
5. Show owner + token URI + rendered NFT metadata image/traits.