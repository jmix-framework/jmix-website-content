# Automatio

Adds an action to list views: ask an AI agent with a web search about the selected record.

## OVERVIEW

The user selects a record, presses the button and types a question. A dialog shows the text of the record that goes along, which the user can change before sending. The answer appears in the same dialog with links to the pages it comes from.

![](./preview1.png)

A large language model at [automatio.ai](https://automatio.ai) writes the answers, so check the sources. An API key is needed: free to start, 1,000 credits, no card; paid plans start at $18 a month.

Main functions:
- Action `automatio_ask` for data grids, and a bean that opens the same dialog from a detail view or for a text of your own.
- Only loaded attributes the user may view are in the text. Ids, system attributes, secrets, collections and files are left out.
- Specific policy `automatio.ask` for the roles that may ask. Other users do not see the button.
- Nothing is sent before the user presses "Ask".

The setup is described in the [README](https://github.com/automatio-co/automatio-jmix).
