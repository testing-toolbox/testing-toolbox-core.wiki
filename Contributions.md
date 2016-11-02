# Table of content

* [Table of content](https://github.com/testing-toolbox/testing-toolbox-core/wiki/Contributions#table-of-content)
* [Importing the project with Eclipse](https://github.com/testing-toolbox/testing-toolbox-core/wiki/Contributions#importing-the-project-with-eclipse)
* [Maven deployment](https://github.com/testing-toolbox/testing-toolbox-core/wiki/Contributions#maven-deployment)
* [Continuous integration](https://github.com/testing-toolbox/testing-toolbox-core/wiki/Contributions#continuous-integration)

# Importing the project with Eclipse

* Start eclipse
* Select `File > Import > Git > Projects from Git > Clone URI`
* Put the following URI on the URI field: https://github.com/testing-toolbox/testing-toolbox-core/
* If you don't have an allowed github user, keep the User and Password fields empty
* Click on `Next > Next`
* Choose `Import as general project`
* Click on `Finish`
* Click right on testing-toolbox-core project, then select `Configure > convert to Maven project`

# Maven deployment

First of all, you need to be allowed to commit in the mvn-repo branch.

Then, you must build all available versions in your target directory.

Then, you must add or edit your .m2/settings.xml file as follows:

```xml
<!-- NOTE: MAKE SURE THAT settings.xml IS NOT READABLE BY OTHERS! -->
<settings>
    <servers>
        <server>
            <id>github</id>
            <username>{your github login}</username>
            <password>{your github password}</password>
        </server>
    </servers>
</settings>
```

Then, you can checkout the project and launch the following maven goals:

    mvn deploy

# Continuous integration

Jenkins : http://comwork.io/jenkins