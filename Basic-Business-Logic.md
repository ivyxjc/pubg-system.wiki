## Player Transmission and Transformation

### Input data example

```json
{
    "type":"player_name",
    "value": "cheese_1109"
}
```

### Procedure
1. Transmission listen the message and then store it into db `RAW_MESSAGE` and send the message wrapped with guid to the queue (kafka) listened by the Transformation
2. Transformation parse the message and store it into table realted to Player

## Player Remediation 
Player Transformation will RPC call the remediation to send the match ids to the downgrade. In this case, the match ids are actually sent to the Match Transmission