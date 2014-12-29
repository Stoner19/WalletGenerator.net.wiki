Here is how to add a new currency to WalletGenerator.net. This how-to is sufficiently detailed that you don't need to be a developer to follow it.

Why should you do that ? We are not a company, just two regular guys having fun on a side project. We have a regular job and it's not always easy to find time to work on it. As you will see, it's not that technical, but time consuming. Also, if we spend less time on adding new currencies, we will be able to spend it on new features.

Before starting, keep in mind that there is some currency that we cannot support. If the developers made some change in the address format, we won’t hack the crypto core of the project and taking the risk to tamper the security of the others currencies.

## Step one: Find the prefixes for the address format of your currency

Each currency use a specific prefix in both public address and WIF private key as a marker of validity of the address. We need to find them to generate valid wallet for your currency. You could find those directly in the source code of software wallet, but it's easier to extract them from actual addresses. If you are curious, you can find more details here: https://en.bitcoin.it/wiki/Technical_background_of_version_1_Bitcoin_addresses

1. Download and run a wallet software for your currency
2. Copy a public address (usually in the "receive" tab)
3. Go to https://walletgenerator.net/ and open the development tools (usually F12) and go to the javascript console.
4. Run the following command with the adress you just copied:
`"0x"+Bitcoin.Address.decodeString('DJYXr7uhXYVNoWnYxtvihJNHvzWXBZfG9G')[0].toString(16)`




https://github.com/MichaelMure/WalletGenerator.net/blob/master/src/janin.currency.js#L77


