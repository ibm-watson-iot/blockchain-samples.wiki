How to Deploy a Sample Contract

 

Here's an example on how to deploy the trade lane sample contract to your IBM Blockchain instance in Bluemix:

Send a POST request to your peer with the payload below.

Example: POST http://ABCD_vp1-api.blockchain.ibm.com:80/chaincode

Payload:
```
{
    "jsonrpc": "2.0",
    "method": "deploy",
    "params": {
        "type": 1,
        "chaincodeID":{
              "path": "https://github.com/ibm-watson-iot/blockchain-samples/trade_lane_contract_hyperledger"
        },
        "ctorMsg": {
            "function":"init",
            "args":["{\"version\":\"4.0\",\"nickname\":\"trade_lane_contract_hyperledger\"}"]
        },
        "secureContext": "dashboarduser_type0_0000011111"
    },
    "id":1234
}
```

### Response
```
{
  "jsonrpc": "2.0",
  "result": {
    "status": "OK",
    "message": "6a76bca9c20ee5418e339484686189cdc5830aca8eff4e1039b4137281da821a08bd0efa0c1f7f2fcb457e95cfca54fce8fb345bd9d72fb3e5b35d590b127a06"
  },
  "id": 1234
}
```

## Example in cURL
```
curl -X POST -H "Accept: application/json" -H "Content-Type: application/json" -d '{
    "jsonrpc": "2.0",
    "method": "deploy",
    "params": {
        "type": 1,
        "chaincodeID":{
              "path": "https://github.com/ibm-watson-iot/blockchain-samples/trade_lane_contract_hyperledger"
        },
        "ctorMsg": {
            "function":"init",
            "args":["{\"version\":\"4.0\",\"nickname\":\"trade_lane_contract_hyperledger\"}"]
        },
        "secureContext": "dashboarduser_type0_0000011111"
    },
    "id":1234
}' "http://ABCD_vp1-api.blockchain.ibm.com:80/chaincode"
```