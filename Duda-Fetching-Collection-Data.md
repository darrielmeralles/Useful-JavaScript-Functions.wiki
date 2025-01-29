```js
fetchCollectionData("Communities");

async function fetchCollectionData(collectionName) {
    try {
        let collectionsAPI = await dmAPI.loadCollectionsAPI();
        let collectionData = await collectionsAPI.data(collectionName).get();
        console.log(`Collection Data for ${collectionName}:`, collectionData);
        
        collectionData.items.forEach(item => {
            console.log("Item:", item);
        });

        return collectionData; // Return the data if needed for further use
    } catch (error) {
        console.error(`Error fetching collection data for ${collectionName}:`, error);
    }
}