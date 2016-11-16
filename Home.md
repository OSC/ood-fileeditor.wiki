#### On OSC Systems, the following commands replicate the above steps.

```bash
$ cd /nfs/gpfs/PZS0645/ood/apps/sys
$ git clone git@github.com:OSC/ood-fileeditor.git file-editor
$ git checkout v1.0.2  # use the latest tag
$ cd file-editor

# bundle install gems into app subdir
$ bin/bundle install --path vendor/bundle

# build assets
$ RAILS_ENV=production bin/rake assets:precompile
$ bin/rake tmp:clear
```