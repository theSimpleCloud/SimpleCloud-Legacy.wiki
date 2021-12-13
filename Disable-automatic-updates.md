To disable the auto updater, you have to append `--disable-auto-updater` at the end of your start command in your start.sh.

So your start.sh should look similar to this:

	screen -S SimpleCloud java -XX:+UseG1GC -XX:MaxGCPauseMillis=50 -XX:CompileThreshold=100 -XX:+UnlockExperimentalVMOptions -XX:+UseCompressedOops -Xmx512m -Xms256m -jar runner.jar --disable-auto-updater