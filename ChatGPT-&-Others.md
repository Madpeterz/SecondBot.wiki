### Config settings
[View config](https://github.com/Madpeterz/SecondBot/wiki/Service-Configs#chatgpt)

### Supported providers
====


| Provider | Access | Website | Models |
|--|--|--|--|
| OpenAI | Paid access required | [View](https://platform.openai.com) | gpt-3.5-turbo, gpt-4-mini, gpt-4-turbo, or newer supporting ChatCompletion |
| Open router | Some free and paid for | [View](https://openrouter.ai/) | Any model supporting ChatCompletion | 


### Example configs (The keys are not real)
====
```
{
"Enabled":"True",
"ApiKey":"I Am A API Key",
"OrganizationId":"none",
"AllowImReplys":"True",
"ImReplyFriendsOnly":"True",
"ImReplyRateLimiter":"3",
"AllowGroupReplys":"False",
"GroupReplyForGroup":"none",
"GroupReplyRateLimiter":"3",
"LocalchatReply":"False",
"LocalchatRateLimiter":"3",
"UseModel":"meta-llama/llama-3.1-8b-instruct:free",
"ChatHistoryMessages":"5",
"ChatPrompt":"respond as if you know what will happen in the next 5 days",
"Provider":"https://openrouter.ai/api/v1"
}
```

```
{
"Enabled":"True",
"ApiKey":"I Am A API Key",
"OrganizationId":"none",
"AllowImReplys":"True",
"ImReplyFriendsOnly":"True",
"ImReplyRateLimiter":"3",
"AllowGroupReplys":"False",
"GroupReplyForGroup":"none",
"GroupReplyRateLimiter":"3",
"LocalchatReply":"False",
"LocalchatRateLimiter":"3",
"UseModel":"gpt-3.5-turbo",
"ChatHistoryMessages":"5",
"ChatPrompt":"respond as if you are a horse that knows its going to the glue factory and you are upset about this fact",
"Provider":"openai"
}
```

### Getting started (Open AI)
you will need a to register an account [Open AI platform](https://platform.openai.com/docs/overview) 

some models / request limits require a paid for account [Usage limits](https://platform.openai.com/settings/organization/limits)

You will want to create a org key for the bot [Create api key](https://platform.openai.com/organization/api-keys)

put the API key into your settings

depending on what models you have access to set the model into the config

set the Provider to: openai



### Getting started (Openrouter)
Goto the website and sign in [Homepage](https://openrouter.ai/)

click on your profile icon (top right) 

select Keys and create a API key [API keys page](https://openrouter.ai/settings/keys)

put the API key into your settings

click Browse from the menu at the top [Models list](https://openrouter.ai/models)

adjust the price filter to show only free providers for prompt price

find a model and test talking to it to see if you like it

click copy on the model tag

![image](https://github.com/user-attachments/assets/41df05fa-ff1a-4f21-ad90-dd6e70efa892)

and put the model into your settings

set the Provider to: https://openrouter.ai/api/v1








