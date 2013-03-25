I have my .git/info/exclude file set to:

<pre>
.DS_Store
.bmx
*.build
</pre>

Also, I have my code synced locally via dropbox, but NOT the .git dir (that just feels wrong). To get this to work on Mac without thrashing, I had to use:

<pre>
git config core.autocrlf true
git config cire.filemode false
</pre>

...this modifies the .git/config file in the local repos.
