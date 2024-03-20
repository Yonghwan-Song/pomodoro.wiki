This is a features page.

# Logging out from app does not reload app itself.
This is an app I liked to use. I noticed that the app is reloaded when a user logs out, and it triggers some HTTP requests. I thought this was a little inefficient. So I tried to find another way. In my app, Timer UI of previously logged-in user is unmounted and a Timer with default settings is mounted without refreshing the app.

[pomofocus.io.logout.webm](https://github.com/Yonghwan-Song/pomodoro/assets/72689705/8e2d60ff-7b92-4645-a6b4-9a87d67fa812)

My app

[myApp.logout-at-three-urls.webm](https://github.com/Yonghwan-Song/pomodoro/assets/72689705/b6f5b4b9-698c-4ed6-8bd4-58af13ae9712)

