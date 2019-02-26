# **Solid**

The Solid sdk is a library created to grab a few cities based in South Africa, with their malls and certain shops in those malls.

# **Android development**

* Written as a JavaLib
* Uses Retrofit2 to communicate with JSON

# **Development Setup**

Before you can use the solidSDK, you will need a strong knowledge on Arrays and forloops to navigate through the responses.

Initialize the Solid sdk by calling;
`SolidSDK solidSdk = new SolidSDK.Builder().build();`

### **Get Cities**

Once this is done, a developer should be able to start using the requests to grab information.

```
ArrayList<City> city = new ArrayList<>();
solidSdk.getCities(new SolidCallback<List<City>>() {

            @Override
            public void onSuccess(List<City> data) {
                city.addAll(data);

                Add city to spinner or RecyclerView
            }

            @Override
            public void onFailure(Throwable t) {

            }
        });
```

### **Get Malls**

Once you have the Cities saved to an array, you can now access what you need. For example;

```
ArrayList<Mall> mall = new ArrayList<>();
solidSdk.getMalls(city.get(0).getId(), new SolidCallback<List<Mall>>() {
            @Override
            public void onSuccess(List<Mall> data) {                
                mall.addAll(data);       

                //Add mall to spinner or RecyclerView
            }

            @Override
            public void onFailure(Throwable t) {
            }
        });
```
This will get all the malls in the first instance of the array City

### **Get Shops**

To grab all the shops per mall, a developer will need to add this;

```
ArrayList<Shop> shops = new ArrayList<>();
solidSdk.getShops(mall.get(0).getId(), new SolidCallback<List<Shop>>() {
            @Override
            public void onSuccess(List<Shop> data) {
                shops.clear();
                shops.addAll(data);

                //Add shops to spinner or RecyclerView

            }

            @Override
            public void onFailure(Throwable t) {

            }
        });
```

They can also grab each shop that is found per city;

```
ArrayList<Shop> shops = new ArrayList<>();
solidSdk.getShopsForCity(city.get(0).getId(), new SolidCallback<List<Shop>>() {
            @Override
            public void onSuccess(List<Shop> data) {
                shops.clear();
                shops.addAll(data);

                //Add shops to spinner or RecyclerView
            }

            @Override
            public void onFailure(Throwable t) {

            }
        });
```
This will grab each shop based on the first instance of the Array.

### **Getting single value results**

This can be done, if the developer knows which exact results they want, for example;

```
City singleCity = new City();
solidSdk.getCity(1, new SolidCallback<City>() {
            @Override
            public void onSuccess(City data) {
                singleCity = data;
                //Single data can be displayed in a string; singleCity.getName();
            }

            @Override
            public void onFailure(Throwable t) {

            }
        });
```
This will grab all the information of the city at the id number you allocate. Allocating 1 will grab all the information that city has, at that id point. This can be done with malls and shops as well.

```
solidSdk.getMall(1, 1, new SolidCallback<Mall>() {
            @Override
            public void onSuccess(Mall data) {
                singleMall = data;
                //Single data can be displayed in a string; singleMall.getName();
            }

            @Override
            public void onFailure(Throwable t) {

            }
        });
```
This will grab the mall at the cityId=1 and where mallId=1. This will allow you to see what shops are in that particular mall, in that particular city.

For shops, something similar will happen; 

```
solidSdk.getShop(1, 1, new SolidCallback<Shop>() {
            @Override
            public void onSuccess(Shop data) {
                singleShop = data;
                //Single data can be displayed in a string; singleShop.getName();
            }

            @Override
            public void onFailure(Throwable t) {

            }
        });
```
We will grab the mallId first, so the mallId=1 and then the shopId next, shopId=1. This will grab the particular shop, based in a particular mall, for the developer to display. 