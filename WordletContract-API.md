``` Cadence
pub contract WordletContract 
    pub resource NFT
        id: UInt64
        metadata: {String: String}

    pub resource interface NFTReceiver 
        pub fun deposit(token: @NFT, metadata: {String : String})
        pub fun getIDs(): [UInt64]
        pub fun idExists(id: UInt64): Bool
        pub fun getMetadata(id: UInt64) : {String : String}
    
    pub resource Collection: NFTReceiver {
        pub var ownedNFTs: @{UInt64: NFT}
        pub var metadataObjs: {UInt64: { String : String }}

        pub fun withdraw(withdrawID: UInt64): @NFT

        pub fun deposit(token: @NFT, metadata: {String : String})

        pub fun idExists(id: UInt64): Bool 

        pub fun getIDs(): [UInt64] 

        pub fun updateMetadata(id: UInt64, metadata: {String: String}) 

        pub fun getMetadata(id: UInt64): {String : String} 

        destroy() 
  
    pub fun createEmptyCollection(): @Collection 

    pub resource NFTMinter 
        pub var idCount: UInt64

        pub fun mintNFT(): @NFT ```