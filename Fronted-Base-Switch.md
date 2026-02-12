async function switchToBase() {
  await window.ethereum.request({
    method: "wallet_addEthereumChain",
    params: [{
      chainId: "0x2105",
      chainName: "Base Mainnet",
      rpcUrls: ["https://mainnet.base.org"],
      nativeCurrency: {
        name: "Ethereum",
        symbol: "ETH",
        decimals: 18
      },
      blockExplorerUrls: ["https://basescan.org"]
    }]
  });
}
