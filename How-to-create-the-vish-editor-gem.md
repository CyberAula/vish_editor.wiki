### Use local files
To use the gem vish_editor with your local files from VISH edit the gemfile of VISH and add the line

```bash
gem 'vish_editor', :path => '../vish_editor/rails'
```

If you make any change in your vish_editor code and want it to be present in VISH exec

```bash
rake vish_editor:prepare
```
This will copy all the needed files to rails folder and from there they will be used in VISH

### Release a new version of the gem
To generate a new version of the vish_editor gem, add all the files unstaged in your local:

```bash
git add .
git commit -am "my message"
```

Now edit the file rails/lib/vish_editor/version.rb and increase the version number. Add a new commit with this change and the message "version bump"

```bash
git commit -am "version bump"
```

Finally you have to enter the rails directory and execute the command:

```bash
rake vish_editor:release
```

### Build a new version of the gem
This command will generate a new version of the gem in local (without uploading it to rubygems). Under pkg folder.

```bash
rake vish_editor:build
```