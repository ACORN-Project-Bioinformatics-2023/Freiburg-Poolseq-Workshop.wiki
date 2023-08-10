1. Use GNU screen to avoid server time-outs.
   When you login to the server type the following to enter a new virtual terminal
   ```
   screen
   ```


2. Use the poolseq_tools container to have access to the required software.
   ```
   singularity shell --bind /home/geneticsShare:/mnt /home/geneticsShare/container_images/poolseq_tools_0.1.22.sif
   ```
   This way you enter the singularity environment and you can execute commands or a script.

3. Execute your script

4. Close the terminal
   
   Don't worry!  Your script is going to continue running.
   

5. Return to your script the next day
   
   Login to the server and then type
   ```
   screen -r
   ```

6. If the script has finished and you no longer need the virtual terminal you can close it by typing:

   ```
   exit
   ```