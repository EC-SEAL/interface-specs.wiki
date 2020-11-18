Note: Currently this is not a full list as some session variables are captured in the [interface-specs YAML](https://github.com/EC-SEAL/interface-specs/blob/master/SEAL_Interfaces.yaml) and thus not specified here, such as dataSet, dataStore.
<sub>
| Variable | Description | Set by   | Used by | Format | structure | Possible values |
| -------- |:-----------:|:---------|:--------| :-----:|:---------:| ----------------|
| <sub>authenticatedSubject</sub>| <sub>Stores the authenticated identity (eIDAS or eduGAIN)</sub>  | <sub>edugain-idp, eidas-idp-ms</sub> | <sub>apigw-client, derivation</sub>|<sub> String </sub>| <sub>dataSet</sub>| - |
| ClientCallbackAddr | URL callback address to module that sent the front-channel API | dashboard, request-manager ms |edugain-idp, eidas-idp-ms, perseal, vc-issuer, link-service, derivation| String | URL|- || edugain-session| Identifier used to retrieve session on response from eduGAIN IdP | edugain-idp |edugain-idp| String | - |- |
| eidas-session| Identifier used to retrieve session on response from eIDAS IdP | eidas-idp-ms |eidas-idp-ms| String | - |- |
| derivation| Type of derivation requested | apigw-client |derivation| String | - |Null, UUID|
| DID| Decentralised Identifier and wallet details | vc-issuer |vc-issuer| Stringified JSON Object | {"iat":,"exp":,"aud": ,"type": ,"value": ,"iss": }|{did: 'did:ethr:0x19029ecf19cecdf2f1227d10c564d5a3d0b28e85',pushToken:'eyJ0eXAiOiJKV1QiLCJhbGciOiJFUzI1NkstUiJ9.eyJpYXQiOjE1ODk3OTAzMDcsImV4cCI6MTYyMTMyNjMwNywiYXVkIjoiZGlkOmV0aHI6MHhkNTAyYTJjNzFlOGM5MGU4MjUwMGE3MDY4M2Y3NWRlMzhkNTdkZDlmIiwidHlwZSI6Im5vdGlmaWNhdGlvbnMiLCJ2YWx1ZSI6ImFybjphd3M6c25zOnVzLXdlc3QtMjoxMTMxOTYyMTY1NTg6ZW5kcG9pbnQvR0NNL3VQb3J0LzkwMzUyZDU1LTlkYTQtMzA5My05ZTdmLTA4M2ZmYmRhMmQ4MyIsImlzcyI6ImRpZDpldGhyOjB4MTkwMjllY2YxOWNlY2RmMmYxMjI3ZDEwYzU2NGQ1YTNkMGIyOGU4NSJ9.AewaOvI-uYk_D9lEKUvexHtdZGd86F0ANBe9CwZsbbogG4zJL2KhMtAbEsAT50OGJoWr7Pz_FX6DPgn9Un-LDwE',boxPub: 'L7CnqYhSZAsbA88w00C/JPSGFPxTqv9Y6w+WfJUK2GE=' }|
| PDS      | Type of Personal Data Store | apigw-client, request-manager | perseal | String | - |Null ,Mobile, Browser, googleDrive, oneDrive |
| linking| Type of linking requested| apigw-client |link-service| String | - | Manual, Automatic|
| lnkReqID| linking Id used to query link request status| link-service |dashboard| String | - | - |
| linkRequest| Contains the linking request of 2 dataSets | apigw-client|link-service| String | https://github.com/EC-SEAL/interface-specs/blob/master/SEAL_Interfaces.yaml#L3339 | - |
| spRequestEP | The SPms end point that indicates the type of request received from the SP | SPms |request-manager| String | - | Null, auth_request, data_query |
| spRequestSource | If the source is identified in a variable in the query from the SP, this is indicated otherwise it is set as Discovery | SPms |request-manager| String | - | Discovery, PDS, SSI, eIDAS, eduGAIN |
| ssiWallet| The wallet type requested | SPms, apigw-client |request-manager, vc-issuer| String | - | Null, uPort |

</sub>