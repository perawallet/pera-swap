# @perawallet/swap

[![npm](https://img.shields.io/npm/v/@perawallet/swap)](https://www.npmjs.com/package/@perawallet/swap)
[![CI](https://github.com/perawallet/pera-swap/actions/workflows/ci.yml/badge.svg)](https://github.com/perawallet/pera-swap/actions/workflows/ci.yml)

Algorand swap utilities and Pera Swap widget integration. Use it to:

- embed the **Pera Swap widget** in an iframe, optionally signing transactions with your own wallet, or
- build your own swap UI on top of the **Pera Swap API** (quotes, transactions, assets).

Ships ESM + CommonJS with TypeScript types. Uses the native `fetch` API.

## Install

```bash
npm install @perawallet/swap algosdk
```

`algosdk` (v3) is a peer dependency, so the `Transaction` objects you receive
come from the same `algosdk` your wallet uses.

## Usage

### Embedding the widget

```ts
import { WidgetController } from '@perawallet/swap'

const iframe = WidgetController.createWidgetIframe(
    { network: 'mainnet', theme: 'dark', assetIn: 0, assetOut: 31566704 },
    { height: '488px' },
)
document.body.appendChild(iframe)

// Or just the URL, for your own <iframe src="...">
const url = WidgetController.generateWidgetUrl({ theme: 'light' })
```

#### Widget options

| Option            | Description                                            | Values                     | Default           |
| ----------------- | ------------------------------------------------------ | -------------------------- | ----------------- |
| `network`         | Algorand network                                       | `'mainnet'` \| `'testnet'` | `'mainnet'`       |
| `theme`           | Widget theme                                           | `'light'` \| `'dark'`      | `'light'`         |
| `assetIn`         | Input asset ID                                         | `number` \| `string`       | `0` (ALGO)        |
| `assetOut`        | Output asset ID                                        | `number` \| `string`       | `31566704` (USDC) |
| `iframeBg`        | Background color                                       | Hex color string           | `#FFFFFF`         |
| `useParentSigner` | Sign transactions in the host page (see below)         | `boolean`                  | `false`           |
| `accountAddress`  | Signer address, only used with `useParentSigner: true` | `string`                   | –                 |
| `widgetUrl`       | Widget to load (see [other widgets](#other-widgets))   | URL string                 | Pera Swap widget  |

`createWidgetIframe(config, options)` also takes `width`, `height`, `className`,
`id` and `title` for the iframe element.

#### Signing in the host page (parent signer)

With `useParentSigner: true` the widget doesn't connect a wallet itself; it asks
the host page to sign. `WidgetController` handles that messaging for you:

```ts
import { WidgetController } from '@perawallet/swap'

const ACCOUNT = 'ABCDEF...'

const url = WidgetController.generateWidgetUrl({
    useParentSigner: true,
    accountAddress: ACCOUNT,
})

const controller = new WidgetController({
    // txGroups are whole, decoded algosdk Transaction[][]. The Pera API has
    // already signed the transactions that aren't from your account: skip
    // them and resolve with your account's signatures, in group order.
    onTxnSignRequest: ({ txGroups }) =>
        peraWallet.signTransaction(
            txGroups.map(group =>
                group.map(txn =>
                    txn.sender.toString() === ACCOUNT
                        ? { txn }
                        : { txn, signers: [] },
                ),
            ),
        ),
    onSwapSuccess: ({ signedTxns }) =>
        console.log(`Swap completed (${signedTxns.length} transactions)`),
})

controller.addWidgetEventListeners()
// When the widget is removed from the page:
controller.removeWidgetEventListeners()
```

If `onTxnSignRequest` rejects, the widget is told signing failed. With Pera
Connect 1.7 or later, asking the wallet to sign a transaction that isn't your
account's (no `signers: []`) fails after the user approves: "Expected 8 signed
transaction(s) from the wallet but received 3".

For security, the controller only accepts messages from (and replies to) the
Pera Swap widget origin, `https://swap-widget.perawallet.app`. A signing
request from an origin that isn't allowed is ignored, with a one-time
`console.warn`.

#### Other widgets

To load another widget, such as the staging one, pass its URL as `widgetUrl`
and its origin in `allowedOrigins` (`https:` origins with no path; `http:`
only for localhost):

```ts
const STAGING_WIDGET = 'https://swap-widget-staging.perawallet.app'
const ACCOUNT = 'ABCDEF...'

const iframe = WidgetController.createWidgetIframe({
    widgetUrl: STAGING_WIDGET,
    network: 'testnet',
    useParentSigner: true,
    accountAddress: ACCOUNT,
})
const controller = new WidgetController({
    allowedOrigins: [STAGING_WIDGET],
    // Sign only your account's transactions, as in the parent signer example.
    onTxnSignRequest: ({ txGroups }) =>
        peraWallet.signTransaction(
            txGroups.map(group =>
                group.map(txn =>
                    txn.sender.toString() === ACCOUNT
                        ? { txn }
                        : { txn, signers: [] },
                ),
            ),
        ),
})
```

#### Messaging the widget

`WidgetController.sendMessageToWidget` posts a message to the widget. Use it to
switch the theme without reloading the iframe:

```ts
WidgetController.sendMessageToWidget({
    data: { type: 'UPDATE_THEME', message: 'dark' },
    targetWindow: iframe.contentWindow,
    // targetOrigin: STAGING_WIDGET, // defaults to the Pera Swap widget origin
})
```

### Using the Swap API

```ts
import { PeraSwap, PeraSwapApiError } from '@perawallet/swap'

const peraSwap = new PeraSwap({
    network: 'mainnet',
    referrerUrl: 'https://myapp.example', // optional, for attribution
})

const { results: quotes } = await peraSwap.createQuote({
    providers: ['tinyman', 'vestige-v4'],
    swapper_address: 'ABCDEF...',
    swap_type: 'fixed-input',
    asset_in_id: 0, // ALGO
    asset_out_id: 31566704, // USDC
    amount: '1000000', // 1 ALGO in microAlgos
    slippage: '0.005', // 0.5%
})

const prepared = await peraSwap.prepareTransactions(quotes[0].quote_id_str)

// ...sign and submit prepared.transaction_groups with your wallet...

// swap_id_str, not swap_id: swap ids exceed 2^53, so the number is rounded.
await peraSwap.updateSwapStatus(prepared.swap_id_str ?? prepared.swap_id, {
    status: 'in_progress',
    submitted_transaction_ids: txIds,
})
```

Report failures too, so Pera can track them:

```ts
await peraSwap.updateSwapStatus(prepared.swap_id_str ?? prepared.swap_id, {
    status: 'failed',
    reason: 'user_cancelled', // 'blockchain_error' | 'invalid_submission' | 'other'
})
```

`reason` is required when `status` is `'failed'`; the API answers 400 without
it.

`pera_fee_amount` is in microALGO. `exchange_fee_amount` is in base units
whose asset depends on the provider, so treat it as informational.

Assets in quotes (`asset_in`, `asset_out`) and from `getAvailableAssets` have
no `is_verified` or `type`; use `verification_tier`, which every endpoint
sends. `logo` is `null` for assets without a logo.

#### Methods

Every request method accepts an optional `AbortSignal` as its last argument.

| Method                                          | Returns                                  |
| ----------------------------------------------- | ---------------------------------------- |
| `createQuote(body)`                             | `Promise<{ results: SwapQuote[] }>`      |
| `prepareTransactions(quoteId, depositAddress?)` | `Promise<PrepareTransactionsResponse>` ² |
| `updateSwapStatus(swapId, body)`                | `Promise<unknown>`                       |
| `getAssets({ asset_ids?, q? })`                 | `Promise<GetAssetsResponse>`             |
| `getAsset(assetId)`                             | `Promise<Asset \| null>` ¹               |
| `searchAssets(query)`                           | `Promise<Asset[]>` ¹                     |
| `getAvailableAssets({ asset_in_id, q? })`       | `Promise<{ results: Asset[] }>`          |
| `getAlgoPrice()`                                | `Promise<{ exchange_price: string }>`    |
| `updateNetwork(network)` / `getNetwork()`       | `void` / `Network`                       |

¹ Resolves to `null` / `[]` instead of throwing when the request fails. ALGO
(id `0`) is not an ASA: `getAsset(0)` always resolves to `null`, and
`getAssets({ asset_ids: ['0'] })` / `searchAssets('ALGO')` don't return it
either. Use `getAlgoPrice()` for its USD price.

² `depositAddress` is deprecated: the v2 API ignores it, so no transfer to it
is added and the output stays in the swapping account. Passing it logs a
one-time `console.warn`.

#### Constructor

```ts
new PeraSwap({ network?, referrerUrl?, fetch? })
new PeraSwap(network?, referrerUrl?) // positional form, still supported
```

Pass `fetch` to use a custom implementation (SSR, tests, retries). The two
forms can't be mixed: a `referrerUrl` after an options object throws.

#### Errors

Non-2xx responses throw a `PeraSwapApiError` with `status`, `url` and the parsed
response `body`. Its `message` is the JSON-encoded body, as in earlier versions.

```ts
try {
    await peraSwap.createQuote(body)
} catch (error) {
    if (error instanceof PeraSwapApiError && error.status === 400) {
        console.error(error.body)
    }
}
```

### Examples

[`examples/react`](examples/react) shows four integrations: widget URL, direct
iframe, custom UI on the Swap API and parent signer. Live at
https://perawallet.github.io/pera-swap/.

```bash
pnpm install
pnpm example:dev
```

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md). In short:

```bash
npm install -g pnpm   # switches itself to the version in package.json
pnpm install
pnpm run setup   # git hooks
pnpm check       # format, lint, typecheck, test, build
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Security

Please report vulnerabilities privately, never in a public issue. See the [security policy](https://github.com/perawallet/.github/blob/main/SECURITY.md).

## License

MIT
