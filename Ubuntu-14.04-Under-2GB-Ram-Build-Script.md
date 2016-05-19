This is a simple build script to generate the iond in a UBUNTU 14.04 Server with under 2GB Ram
You will need root access to the server to run this script.

Step 1: Login to Server as Root

Step 2: Enter Command Below

    nano iondbuilder.sh

Step 4: Download File using command below

    wget https://gist.githubusercontent.com/IonomyGuy/407524db3dff861756854a2b98bcb3a5/raw/79bfe3430016f70f961a5f35a1e045b7fe5e9da6/iondunder2gbbuilder.sh

Step 5: Press Ctrl + x to Save and exit nano

Step 6: Enter Command Below

    chmod +x iondunder2gbbuilder.sh

Step 7: Run Command Below

    bash iondunder2gbbuilder.sh

Step 8: Sit back and watch the fun (Get a coffee. Watch your Favorite episode of Bob Ross.)

Step 9: Edit ion config file with command below

    nano ~/.ion/ion.conf

Step 10: Modify rpcuser and rpcpassword

Step 11: Precc Ctrl +x to Save and exit nano

Step 12: Run iond with command below

    iond