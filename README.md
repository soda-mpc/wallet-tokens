Token metadata for Soda Labs wallets.

To the extent possible under law, Soda Bubble Labs LTD has waived all copyright
and related or neighboring rights to this token metadata. See LICENSE (CC0 1.0
Universal).

The data is published this way so wallets, explorers and aggregators can
redistribute it without attribution obligations. Token names, symbols and logos
referenced here may be trademarks of their respective owners; CC0 covers this
compilation, not those marks.

## Fields

Entries live under `tokenIcons.<chainId>.<token address>`:

- `iconUrl`: the token's icon, an https URL. Icons live in this repo's `icons/` folder and are linked as
  `https://raw.githubusercontent.com/soda-mpc/wallet-tokens/master/icons/<file>`, from every branch, so this
  repo is the one place for token metadata and icons. To add or change an icon, add the file under `icons/`
  (square, about 256 px; SVG or PNG) on `master` first, then point entries at it.
- `name`, `symbol`: display overrides; the on-chain values are used when absent.
- `coingeckoId`: CoinGecko coin id used for USD prices (e.g. `usd-coin`), on the underlying or the private entry.
  Without one, only USD stablecoins are valued (at $1).
- `usdPrice`: fixed USD price for a token with no market (e.g. a testnet mock); a `coingeckoId` price wins when present.
- `default`: set `true` on a private (pERC20) token to show it on the wallet dashboard.
  Mainnet and testnet wallets read this same file, and each checks only its own chains:
  once any of its chains has a `default` token, that wallet shows only `default` tokens.
- `gasless`: set `true` on a private (ERC-7984) token to have the wallet's relayer pay the gas of its calls
  (gasless transfers, note pool deposits and spends, unwrap claims). The relayer pays for no other token, so
  setting it is a decision to fund that token's transactions; removing it stops the funding within minutes.

## Icons

`icons/` holds every icon the list uses; `defaultIcon` (`icons/default.svg`) is shown for tokens without an
entry. Wallets load them straight from GitHub (`raw.githubusercontent.com`, cached for 5 minutes), so a change
here reaches the wallets without a wallet release.

