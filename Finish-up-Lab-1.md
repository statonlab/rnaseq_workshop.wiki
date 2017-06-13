Yesterday, we ended at MultiQC. Today, lets log back in and get to the correct project directory:
```
cd /lustre/medusa/$USER/rnaseq/analysis/03_multiQC
ls -l *html
```
Hopefully you see a file called multiqc.html and it is not empty. To view we need to move this to our local computers. 

## File Transfer
You have two options. The first is secure copy on the command line, which is more efficient and easier (once you are familiar with unix). _(Warning: Secure copy will not work for PuTTY users!)_ The second is FileZilla, which is more intuitive and has a GUI interface.

### Secure Copy

Open a new terminal and **do NOT** log into beacon. 
1) Figure out where you are on your computer.
```
pwd
```
2) Find your Desktop. 

- For Mac, the Desktop is typically located in your home directory.  To navigate, type
```
cd /Users/yourusername/Desktop
```

- For Windows (In my case, windows 10), it likes this:
```
cd /c/Users/UserName/Desktop/
```

3) Once you are on your desktop, you can secure copy the files. The command `scp` is structured like this if you are copying from a remote location to your local machine:

```
scp remoteuserid@remotehost:remotefilelocation localfilelocation
```
**In our case:**
```
scp USER@login.beacon.nics.utk.edu:/lustre/medusa/USER/rnaseq/analysis/03_multiQC/multiqc_report.html ./
```

### FileZilla
Transfer html output to a local computer using **fileZilla**. First, you will need to set up a site in the site manager. Here are the critical fields to enter

- Host: ``login.beacon.nics.utk.edu``
- Port: 22
- Servertype: SFTP
- Logontype: Interactive
- User: ``$USER_NAME``

And last (because it changes every 30 seconds):
- Password: ``PIN+Token``

Now you can paste in the file location on the right side and drag and drop the file to your own computer. You'll probably have to type in the PIN+TOKEN a few more times.

