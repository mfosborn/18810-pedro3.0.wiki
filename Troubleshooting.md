# Troubleshooting
## Common Android Studio Errors:
### Gradle 'offline mode'
Sometimes, your code may fail to compile and throw the following error:  
`Unknown host 'repo.maven.apache.org: nodename nor servname provided, or not known'. You may need to adjust the proxy settings ..`  
I solved this by first switching from the robot's WiFi network to one with internet access. Then, you can do a Gradle build (click the elephant button on the top bar, followed by the hammer) and switch back onto the robot's wifi to upload the program.

## Common Pedro Pathing / Tuning Errors
### Pedro Pathing throws errors mid-tuning
I've had the autotuners fail in the past, throwing various errors. All of these have been alleviated by ensuring that Pedro Pathing and the FIRST SDK are both up-to-date.

### Misc. Pedro Pathing issues
For other Pedro Pathing issues, you can join their [Discord server](https://discord.gg/2GfC4qBP5s) to ask for help. Prior to asking in the Discord, please check their [troubleshooting page.](https://pedropathing.com/docs/pathing/faq)