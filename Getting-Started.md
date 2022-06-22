# About
- Maneki Neko is a powerful Discord bot focused in **roleplay** and **economy** features, but also she has **configuration commands**, **miscellaneous commands**, **utilities commands** and **social commands**.
- [Invite Me!](https://discord.com/oauth2/authorize?client_id=789196560415064085&scope=bot&permissions=278099520576)
- [Community and Support](https://discord.gg/7UeV8jFz6m)
- **Main Language:** `American English`; changeable to `Portuguese Brazilian`.
- **Default Prefix:** `.`
- Made in [JavaScript](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript) using the [eris](https://abal.moe/Eris/) library.

[![DevServer](https://discordapp.com/api/guilds/721384921679265833/widget.png?style=shield)](https://discord.gg/7UeV8jFz6m)

# How It Works
- Global economy
- Each server is like a city; this city (server) may have a delegate (or more), a policeman (or more), a fireman (or more). You can add a delegate on your server creating a role named `ManekiSheriff` and giving it to someone; and you can add a colonel of firemen creating a role named `ManekiColonel` and giving to someone. To add more policemen and more firemen, use the `.addpolice` and `.addfireman` commands.
  - If the roles `ManekiSheriff` and `ManekiColonel` exist and the message's author don't have any of these roles, I'll ignore. Else, the command will work if the message's author has the `Ban Members` permission.
  - Initially, each city has 10 vacancies for firefighters and policemen. To be able to open +10 vacancies, it's necessary for the city to raise +10 levels.
  - For example, if the city upgrades to level 10, it will now have 20 slots for firefighters and police officers. If the city upgrades to level 20, it will now have 30 slots, and so on...
- Some RP commands use up some energy points. So it's important that you keep an eye on the percentage of your energy from the `.profile` command.
  - **"But what happens if life comes in at 0%?"** you might be wondering. The user dies. And when he dies, he is not able to interact with the bot for 1 hour. After this time has passed, he can use the commands again.
  - If user isn't dead, and the energy percentage is less than 100%, his energy will increase by 5% every 1 hour.