Gitter chat:  https://gitter.im/cvogt/cbt

#### Want to contribute? Look at these:
* [Milestone 1.0](https://github.com/cvogt/cbt/issues?q=is%3Aopen+label%3A%22help+wanted%22+milestone%3A1.0)
* [Milestone 1.1](https://github.com/cvogt/cbt/issues?q=is%3Aopen+label%3A%22help+wanted%22+milestone%3A1.1)
* [Milestone 1.2](https://github.com/cvogt/cbt/issues?q=is%3Aopen+label%3A%22help+wanted%22+milestone%3A1.2)
* [Backlog](https://github.com/cvogt/cbt/issues?q=is%3Aopen+label%3A%22help+wanted%22+milestone%3Abacklog)

#### Talks about CBT
(Be aware that CBT is currently moving fast - some info and apis in the talks may be outdated.)
* Scala Days Chicago 2017 [video](https://www.youtube.com/watch?v=-2aMaAPQ35s)
* Scala World September 2016 [slides](https://docs.google.com/presentation/d/1odc1NbkpXPFuhnln-rusB1Dkk3dz7yOeHh0C9WDHodk/)
* Scala Days NYC May 2016 [video](https://www.youtube.com/watch?v=d4QheVMJk7E) | [slides](https://docs.google.com/presentation/d/1dZ7f6cETFecfjiqQvVsYtXdUQxZzan8gS_XJZoWbF7M/)
* Scalapeno April 2016 [video](https://www.youtube.com/watch?v=dL362BM8x_s) | [slides](https://docs.google.com/presentation/d/1JY9_JnGO0I41X55RChlwVO-7PIqHQ3QCVCBn4CD5zZA/)
* NEScala March 2016 [video](https://www.youtube.com/watch?v=5HfKw3hgdOM) | [slides](https://docs.google.com/presentation/d/1ikm74EjZ7Gw6sxX7P5sy76WfNw5RsxHiKoR62qgpXaM/)

#### Examples
* https://github.com/cvogt/cbt/tree/master/examples

#### Built-in plugins
* https://github.com/cvogt/cbt/tree/master/plugins

#### Projects build with CBT

* https://github.com/xdotai/lens
* https://github.com/xdotai/diff
* https://github.com/xdotai/free-software-build

#### Tipps and Tricks
If you want to add CBT's maven cache to SBT's resolvers, this does the job.

`resolvers += "CBT Maven Cache" at "file://"+Path.userHome.absolutePath+"/<path-to-cbt>/cbt/cache/maven"`

#### Other stuff
[[classloader notes]]

##### Libraries that may come in handy at some point
* https://github.com/HouzuoGuo/schale