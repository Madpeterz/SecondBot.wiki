# Supported providers

| Provider | Access | Website | Models |
|--|--|--|--|
| [Openrouter](https://github.com/Madpeterz/SecondBot/wiki/ChatGPT-&-Others#openrouter) | Some free and paid for | [View](https://openrouter.ai/) | Any model supporting ChatCompletion | 
| [OpenAI](https://github.com/Madpeterz/SecondBot/wiki/ChatGPT-&-Others#openai) | Paid access required | [View](https://platform.openai.com) | gpt-3.5-turbo, gpt-4-mini, gpt-4-turbo, or newer supporting ChatCompletion |
| [Together AI](https://github.com/Madpeterz/SecondBot/wiki/ChatGPT-&-Others#together-ai) | 1 free model and some credit to get started | [View](https://together.ai) | Any model supporting ChatCompletion |
| [Arli AI](https://github.com/Madpeterz/SecondBot/wiki/ChatGPT-&-Others#arliai) | Free for non fine tuned Small/Medium models with paid for access for better | [View](https://www.arliai.com/) |  Any model supporting ChatCompletion |


***

## openrouter

### Example config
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

### Getting started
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

***

## OpenAI

### Example config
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

### Getting started
you will need a to register an account [Open AI platform](https://platform.openai.com/docs/overview) 

some models / request limits require a paid for account [Usage limits](https://platform.openai.com/settings/organization/limits)

You will want to create a org key for the bot [Create api key](https://platform.openai.com/organization/api-keys)

put the API key into your settings

depending on what models you have access to set the model into the config

set the Provider to: openai


***

## Together AI

### Example config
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
"UseModel":"meta-llama/Llama-Vision-Free",
"ChatHistoryMessages":"5",
"ChatPrompt":"respond as if you fear someone will say the codeword yellow and your arm will fall off",
"Provider":"https://api.together.xyz/v1"
}
```
### Getting started
Goto the website and sign in [Homepage](https://api.together.ai/signin)

copy the API key into your settings

open the models page [Models list](https://api.together.ai/models)

find a model 

click copy on the model tag

![image](https://github.com/user-attachments/assets/3bd5ec43-cb3e-4310-9d53-8bce8a383617)


and put the model into your settings

set the Provider to: https://api.together.xyz/v1

***

## arliai

### Example config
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
"UseModel":"Mistral-Nemo-12B-Instruct-2407",
"ChatHistoryMessages":"5",
"ChatPrompt":"respond as helpful as you can as if you where a hyper active 20 year old college dropout ex cheerleader",
"Provider":"https://api.arliai.com/v1"
}
```

### Getting started
Goto the website and sign up [Homepage](https://www.arliai.com/signup)

click on your profile icon (blue icon of a guy) [https://www.arliai.com/keys]

goto Keys and create a API key

![image](https://github.com/user-attachments/assets/a7227910-6537-471a-9af3-3551ee7a15f6)

put the API key into your settings

click on models and look for small/mid models with no fine tuning [View models](https://www.arliai.com/models)

Highlight and copy the model name

![image](https://github.com/user-attachments/assets/4cbdc02e-ae3b-4750-a2b7-452cbc482a84)

and put the model into your settings

set the Provider to: https://api.arliai.com/v1

***







