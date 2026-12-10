# Azure Storage Queue Custom Integration

[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=standsi&repository=AzureStorageQueue)

This custom integration supports:

- Receiving JSON messages from an Azure Storage Queue and firing the `azure_storage_queue_message` event.
- Sending payloads (string or structured JSON) to a configured send queue.
- Multiple config entries, each with one or both of:
  - `queuename` (receive queue)
  - `send_queuename` (send queue)

**See below for use-case discussions for this integration**

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=azure_storage_queue)

## Configuration

You can create configuration entries to connect to one or more Azure storage accounts, specifying a connection string (under Access Keys in your storage account blade), either or both send and receive queue names and the storage account name:

![queue config](https://raw.githubusercontent.com/standsi/AzureStorageQueue/refs/heads/main/docs/azureStorageQueueConfig.png)

The connection string and the queue name(s) must be valid in Azure and are checked when the config is created.  Any error will be shown and the config cannot be used.  The account name is a string used to form the names used by the automation UI pickers as noted below.  It does not have to match the Azure storage account name but it could be confusing if it doesn't.  But you could styalize the azure name since it can only be lowercase.  For example, `eventaccount` could become `EventAccount`.

## Important Configuration Rules

### 1) Send and receive queue names in a single entry must differ

A single config entry cannot use the same queue name for both send and receive.

### 2) Duplicate receive queue configs are blocked (same account)

To avoid race conditions where one entry dequeues messages before another trigger sees them,
a second config entry with the same:

- Azure connection string, and
- receive queue name (`queuename`)

is rejected during config flow with an error.

If duplicate receive queue entries already exist from older configurations, setup logs a warning
that either entry may consume messages.

### Config Naming Behavior

Default generated names are:

- send-only: `<account>: <send_queue>`
- receive-only: `<account>: <receive_queue>`
- combined send+receive: `<account>: <send_queue> / <receive_queue>`

The combined naming helps disambiguate entries in automation selectors.

## Message Receive Automation Trigger Options

### Device trigger (UI-friendly)

Use the device trigger type:

- `azure_storage_queue.message_received`

In the automation editor, add a device:

![trigger 1](https://raw.githubusercontent.com/standsi/AzureStorageQueue/refs/heads/main/docs/addQueueTrigger1.png)

Then pick the trigger:

![trigger 1](https://raw.githubusercontent.com/standsi/AzureStorageQueue/refs/heads/main/docs/addQueueTrigger2.png)

This is convenient in the visual editor, but it is tied to Home Assistant `device_id`.
If a device/config entry is deleted and recreated, `device_id` changes and existing device-trigger
automations must be reselected.

### Integration trigger (more stable across device recreation)

You can use the custom trigger platform, although it is not available  in the automation editor. Instead edit directly in YAML:

```yaml
triggers:
  - trigger: azure_storage_queue.message_received
    receive_queue_name: my-receive-queue
```

Supported trigger fields:

- `config_entry_id`
- `device_id`
- `receive_queue_name`

Specify at least one field. You can combine them for stricter matching.

## Event Metadata

Receive events include source metadata under:

- `_azure_storage_queue`

with keys:

- `config_entry_id`
- `receive_queue_name`

Example template usage:

```jinja2
{{ trigger.event.data._azure_storage_queue.receive_queue_name }}
```

## Send to Azure Queue

You can use the **Azure Storage Queue: Send Message** action in an automation to send a json data message to an azure queue.   First create a config entry in the integration with only a *Send queue name* (plus the required connection string and account name).  Then add the action to your automation and pick that queue configuration:

![send queue action](https://raw.githubusercontent.com/standsi/AzureStorageQueue/refs/heads/main/docs/SendQueueAction.png)

Format a message either as plain text (such as a sensor reading) or as a dictionary of name/value pairs as shown.  When this message is send an encapsulating "data" property is wrapped around the message to ensure json at the queue.  In this example the queue message ends up as:

![send queue msg](https://raw.githubusercontent.com/standsi/AzureStorageQueue/refs/heads/main/docs/sendQueueResults.png "Azure Queue Inspector")

## Using single config for send and receive

As a convenience the integration allows a single config entry to be created that has both send and receive queues to be specified together.  The receive trigger and send action are used in the same way as shown above but the same queue config is selected for each, formatted like `<account>: <send_queue> / <receive_queue>`.  For example the trigger might look like:

![trigger combined](https://raw.githubusercontent.com/standsi/AzureStorageQueue/refs/heads/main/docs/queueTriggerCombined.png)

while the action might be:

![action combined](https://raw.githubusercontent.com/standsi/AzureStorageQueue/refs/heads/main/docs/sendQueueActionCombined.png)

While there are no functional differences in using a combined config entry, it can be useful for managing the Azure connection.  For example, disabling the entry in the integration panel turns off all activity with the azure storage account.

Note that the restrictions mentioned above still apply to a combined config entry:  the send and receive queue names must be different in the combined config; and neither the send or receive queue names can be in any other config with the same connection string.

## Use Cases

One of the uses for the **queue receive function** of the integration is to be able to get notifications and data from some of the more complex Microsoft environments without directly exposing your Home Assistant installation.  An example (and the case that was the driver for me in creating this integration) is email from Microsoft 365.  The IMAP integration in HA cannot authenticate to MS 365 so an indirect method was needed.  The emails in question were delivery notifications that may indicate an overnight delivery where I wanted lights to be turned on during the window only.  I first tried forwarding specific email to a dedicated gmail account and processing those with the HA IMAP integration.  While this worked I ended up with another email account to manage.  So I wrote this integration and created a simple Azure Logic app that handles all the MS365 mail interaction and filtering before putting the data on the queue being monitored by HA:

![logic app](https://raw.githubusercontent.com/standsi/AzureStorageQueue/refs/heads/main/docs/azureLogicApp.png)

This works reliably because the Logic App mail connector is integrated in the authentication environment and the event bus of the mail system.  On the HA end I have two simple automations: one to receive from the queue and turn on an input boolean if the email text indicates an overnight time; and a second to turn on the lights at a specfic time if the boolean is on.

For the **queue send function** the use cases include logging and data analysis.  Azure storage accounts are cost effective and highly tuned to be analyzed by various compute functions on the platform, including AI driven applications.




