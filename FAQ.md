# Frequently Asked Questions

* Q: How would I source / run a different project file?
  * A: Using `.` to source a file is not supported when building with shuttle. To source a file, you must use the `source` command and you must reference a directory relative to the project root.<br>Example:<br>`source ./src/main2.bash`<br>NOT: `source /home/user/example/src/main2.bash`
