# Context

To keep track of period my fiance is using some random app from google store.
This app allows her to do simple tasks like:

- record the start date of period
- record the duration of period
- show graph with time between period
- Calculate avg time between and guess date of next

Those things are great for her, but they come with a big price. On each app start there is an ad. While using there is also a lot of banner ads. Because of this I want to create my own application without ads and add some new features.

---
# Design

## Functional requirements

- **Main Page**
```
Main view with countdown, basic metrics and button to start period.
```
- **Calendar Page**
```
Additional view with per month calendar with per day info about woman circle.
Possibility to add notes, modify start and duration of perdiod.
```
- **Report Page**
```
Additional view with more specific metrics.
```
- **Period Page**
```
Additional 'hidden' view where you can make 'request' to your connected person.
Write messages, show what you want and how you feel, so they can make it happen.
```
---

## Non-Funtional requirements
- **Security:** Sensitive user data should be stored ONLY on user device. Project RED shouldn't encrypt data on its own but use default android storage encryption. In case of backups (later on it) before sending data from local phone data should be encrypted by project RED.
- **Backups:** User should be able to create backups in cloud. We don't want to have any servers on our own, so user should connect google account and have backups on 'their' cloud.
- **User Experience:** The interface should be intuitive and easy to navigate. UI should be made in more 'girl' mode.
- **Performance:** Because this app should be mostly run locally, app should handle single user without slowing down and with no downtime.