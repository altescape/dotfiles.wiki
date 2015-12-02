Create a simple script to print the current user (note the cool cat hack to save opening an editor):
```Shell
export STICKY_FILE="/$HOME/setuid-test.sh"
cat > $STICKY_FILE << EOF
herdoc: #!/bin/bash
herdoc:echo "They call me..."
herdoc:whoami
herdoc:EOF
```

Make it executable:
```Shell
chmod 755 /$HOME/setuid-test.sh
```

Test it
```Shell
$STICKY_FILE
They call me...
michaelwatts
```

source: https://www.youtube.com/watch?v=1H3Jf1X8rwI