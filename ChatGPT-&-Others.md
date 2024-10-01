### Supported providers
====

| Provider | Access | Website | Models |
| ==== | ==== | ==== | ==== |
| OpenAI | Paid for (depending on model) | [View](https://platform.openai.com) | gpt-3.5-turbo, gpt-4-mini, gpt-4-turbo, or newer supporting ChatCompletion |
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





