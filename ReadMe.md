# **Solid**

The Solid sdk is a library created to grab a few cities based in South Africa, with their malls and certain shops in those malls.

# **Android development**

* Written as a JavaLib
* Uses Retrofit2 to communicate with JSON

# **Development setup**

Initialize the Solid sdk by calling;
`SolidSDK solidSdk = new SolidSDK.Builder().build();`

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
        });```
