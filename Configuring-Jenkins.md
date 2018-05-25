JENKINS-HOME folder is created in 

1. the _project.build.directory_ for maven projects
1. the _current working directory_ else

If one of the following folders exists, the contents are copied to JENKINS-HOME before start up.
 
1. JENKINS-HOME-TEMPLATE
1. src/test/resources/JENKINS-HOME-TEMPLATE
1. src/test/resources/JENKINS-HOME

You can configure Jenkins via [hook scripts](https://wiki.jenkins.io/display/JENKINS/Groovy+Hook+Script)