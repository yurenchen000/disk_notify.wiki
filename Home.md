Welcome to the disk_notify wiki!

# backends

## telegram

how to get bot_token and chat_id?
1. create or get your bot  
https://core.telegram.org/bots#how-do-i-create-a-bot  
[@BotFather](https://t.me/botfather) will send you bot_token like this:  
4839574812:AAFD39kkdpWt3ywyRZergyOLMaJhac60qc

2. get chat_id via api  
https://core.telegram.org/bots/api#getupdates  
`BOT_TOKEN='put your bot token'`  
`curl -s "https://api.telegram.org/bot$BOT_TOKEN/getUpdates" | jq`  
pick the .chat.id from result json
