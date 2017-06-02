The following is how you can get the sidecar to work within your HumHub installation.

1. Before enabling you must sign up on [Gitter.im](https://gitter.im)
2. Go to [Gitter Sidecar](https://sidecar.gitter.im/) enter your Gitter.im chat room name (e.g the ending of the url that is given to your Gitter chat room.)
3. Go into `/modules/Gitter/widgets/views/gitterframe.php` on [line 13](https://github.com/GreenVolume/humhub-gitter-module/blob/dev/widgets/views/gitterframe.php#L13) add your snippet you got from Gitter Sidecar.
4. Enable the Gitter Module from your `ACP > Modules > Installed Modules List`