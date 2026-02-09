Для интеграции с телеграмом используется mcp сервер chaindead/telegram-mcp
Для его работы нужно создать приложение в телеграмме https://core.telegram.org/api/obtaining_api_id
Потом авторизоваться в телеге используя полученные app-id и api-hash 
    npx -y @chaindead/telegram-mcp auth --app-id  --api-hash  --phone 

В файле seen_messages.json хранятся timestamp просмотренных публикаций