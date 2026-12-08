# Weather Update Automation Using Zapier

## Project Overview

The Weather Update Automation is a scheduled workflow built with Zapier to retrieve current weather information and send personalised weather notifications through Gmail and Telegram.

The automation runs every day at 7:00 AM, including weekends. It checks the current temperature and uses conditional branching to determine which notification to send.

## Workflow (ZAP) Screenshot

<img width="1366" height="551" alt="Snapshot (1)" src="https://github.com/user-attachments/assets/62380824-9052-449d-a494-da4c68cf96b9" />

## How the Workflow Works

The workflow consists of the following steps:

### 1. Schedule by Zapier (Trigger)

Triggers the automation automatically every day at 7:00 AM, including weekends.

### 2. Weather by Zapier (Get Current Weather)

Retrieves current weather information using the configured geographical coordinates:

- Latitude: 9.0°N
- Longitude: 4.5°E
- Unit System: SI

The retrieved information includes the current temperature and weather summary.

### 3. Paths by Zapier (Conditional Branching)

Evaluates the retrieved temperature and determines which of the two notification paths to follow.

**Path A: Temperature Below 20°C**

When the temperature is below 20°C, the workflow follows this path and performs two actions:

- **Gmail:** Sends an email notification with the message: "Today is cold; dress warmly."
- **Telegram:** Sends the same weather notification through a Telegram bot.

Both notifications include the current temperature and weather summary.

**Path B: Temperature 20°C or Above**

When the temperature is 20°C or above, the workflow follows this alternative path and performs two actions:

- **Gmail:** Sends an email notification with the message: "Today looks good. Have a great day!"
- **Telegram:** Sends the same weather notification through a Telegram bot.

Both notifications also include the current temperature and weather summary.

## Workflow Architecture

```text
Schedule by Zapier
(Every Day at 7:00 AM)
          |
          v
Weather by Zapier
(Get Current Weather)
          |
          v
Paths by Zapier
(Temperature Check)
          |
     _____|_____
    |           |
    v           v
  Path A      Path B
 Below 20°C   20°C or Above
    |           |
    v           v
   Gmail       Gmail
    |           |
    v           v
 Telegram     Telegram
```

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Zapier | Workflow automation |
| Schedule by Zapier | Triggers the workflow daily |
| Weather by Zapier | Retrieves current weather information |
| Paths by Zapier | Handles conditional branching |
| Gmail | Sends weather notifications |
| Telegram Bot | Sends weather notifications |

## Testing and Validation

The workflow was tested using different temperature conditions to verify that both conditional paths worked as expected.

The following scenarios were tested:

- Temperature below 20°C.
- Temperature above 20°C.

After testing both paths and reviewing the workflow, the Zap was published.

A successful scheduled execution delivered the morning weather notification through Telegram and Gmail.

**Example of a received Telegram notification:**

```text
Hello Mr. Ibrahim,

Today looks good. Have a great day!

Temperature: 23.64°C
Summary: Passing clouds. Warm.
```

## Key Concepts Demonstrated

- Scheduled workflow triggers.
- Weather data retrieval.
- Conditional logic.
- Workflow branching using Paths.
- Email notification automation.
- Telegram bot integration.
- Multi-application integration.

## Conclusion

This project was my first hands-on automation built with Zapier. It provided practical experience in creating, testing and publishing an automated workflow that retrieves current weather information, evaluates temperature conditions and delivers notifications through Gmail and Telegram.

It also reinforced the importance of testing workflows and ensuring that each conditional path performs its intended actions.
