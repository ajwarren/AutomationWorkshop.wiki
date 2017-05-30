Add introduction here about test automation development environment.

This is what I find is helpful to get up and running on any Windows system:
1. Install browser (Chrome, Firefox)
1. Install Firebug and Firepath plugins on Firefox
1. Install Git (www.git-scm.com).
1. Install latest JDK (1.8)
1. Download Maven and add to System Path variable
1. Download both browser Drivers (e.g. ChromeDriver, FirefoxDriver) and add each to System Path variable. (NOTE: Ensure that the version meets requirements for the Selenium version you plan to use.)
1. Install IntelliJ IDEA with default plugins, just ensure you also configure JUnit and Git plugins).
1. Configure a Remote git repo (I recommend BitBucket since you can have private repos, or Github to let it all hang out).
1. Create Maven project in IntelliJ with the IntelliJ project root as the Git repo root.
1. Configure IntelliJ project to sync with the remote repo in BitBucket/Github.