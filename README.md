
# Node-RED MQTT Data Monitoring and Dashboard

## Aim
To build a Node-RED flow that receives MQTT data, processes it and displays a live value.

## Learning Objectives
- Use MQTT input/output nodes.
- Process messages with a Function node.
- Display data on a dashboard.
- Deploy and test a reusable flow.

## Required Components / Software
- PC/Raspberry Pi/edge computer
- Node-RED
- MQTT broker
- ESP32 MQTT publisher
- Browser

## Theory
Node-RED is a low-code, event-driven programming tool built around flows and messages. An MQTT-in node receives broker messages; Function/Change/Switch nodes can transform data; a dashboard or other output node can visualize the result. Modern Node-RED installations may use different dashboard packages, so the lab should use the dashboard package available in the institution environment.

## Connection / Tag Table

| Point | Connection | Purpose |
|---|---|---|
| MQTT in | `lab/esp32/analog` | Payload from ESP32 |
| Function | Convert payload to number/object | `msg.payload` |
| Gauge/Chart | Display live value | Browser dashboard |

## Procedure
1. Start Node-RED and open the editor.
2. Configure the MQTT broker connection.
3. Add MQTT-in → Function → Debug.
4. Verify numeric data in the Debug sidebar.
5. Add a dashboard gauge and chart node available in the lab installation.
6. Deploy and open the dashboard URL.

## Program / Logic

### Function Node Example

```javascript
// Convert a numeric MQTT payload to a clean object

let v = Number(msg.payload);

if (Number.isNaN(v)) return null;

msg.payload = {
    value: v,
    timestamp: new Date().toISOString()
};

return msg;
```

### Optional Threshold Node Logic

```javascript
msg.alarm = Number(msg.payload.value) > 2500;
return msg;
```

## Expected Output

ESP32 value → MQTT broker → Node-RED → processing → dashboard + debug output.

## Output
<img width="1911" height="988" alt="Screenshot 2026-12-18 222541" src="https://github.com/user-attachments/assets/02631a4c-02b4-43ae-8370-3ab9234a57ab" />

<img width="1340" height="845" alt="Screenshot 2026-12-18 222803" src="https://github.com/user-attachments/assets/bd60fac6-2b57-4e5b-a7c4-2586abe69198" />

## Result
A live MQTT value is received, processed and displayed through Node-RED.
