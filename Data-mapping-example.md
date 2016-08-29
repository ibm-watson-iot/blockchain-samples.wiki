This page provides an example of the syntax used in the 'Device Data Map' configuration step of the IBM Watson IoT Platform's blockchain extension feature. 

As an example, let's map the [Trade Lane](https://github.com/ibm-watson-iot/blockchain-samples/tree/master/trade_lane_contract_hyperledger) sample contract to a [simulated device](https://github.com/ibm-watson-iot/blockchain-samples/wiki/Device-Simulator-with-Node-Red), which sends messages like this:
```json
{
  "packageNum":"ABC123456",
  "coord":
  {
    "lat":29.42,
    "lon":-98.49
  },
  "company":"ACME Corporation",
  "avgTemp":"-21.6"
}
```


Here's the data map showing the desired assignment between Contract and Message properties:

| Contract Property    | MQTT Message Property |  
|----------------------|-----------------------|
| assetID (required)   | packageNum            |
| location.latitude    | coord.lat             |
| location.longitude   | coord.lon             |
| carrier              | company               |
| temperature          | avgTemp               |
 


Here's a screenshot of the actual 'Device Data Map' configuration screen:
![](https://github.com/isramos/blockchain-samples/blob/master/wiki/img/data_map_example_filled.png)
