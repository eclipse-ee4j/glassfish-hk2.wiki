# How to release


1. Create a release record in https://projects.eclipse.org/projects/ee4j.glassfish/governance
 - version number should be ${VERSION}-hk2
 - no review required for service releases
 - for major and minor releases, a progress review is required if it's more than 1 year since the last progress review
2. Release to staging area via the Jenkins job [all-projects_1_build-and-stage](https://ci.eclipse.org/glassfish/view/All%20Projects/job/all-projects_1_build-and-stage/)
  * PROJECT=hk2
  * If build successful, it will create a new staging repository. You can find the repository ID in the console log, search for "STAGING_REPO_ID". This repository should be visible in the [Jakarta Staging repository](https://jakarta.oss.sonatype.org/#view-repositories;staging~browsestorage), under "Nexus Managed Repositories". It should be also available at https://jakarta.oss.sonatype.org/content/repositories/${REPO_ID}/
3. Verify artifacts are staged in the combined [Jakarta Staging repository](https://jakarta.oss.sonatype.org/#view-repositories;staging~browsestorage)
4. If needed, test the staged version.
5. Dry run releasing to Maven Central with the Jenkins job [all-projects_3_staging-to-release](https://ci.eclipse.org/glassfish/view/All%20Projects/job/all-projects_3_staging-to-release/)
 * STAGING_DESC=org.glassfish.hk2:hk2 
 * DRY_RUN=true (checkbox checked)
 * After successful run, check console log. Make sure that at the end of the output, only one repository ID is echoed. If multiple repositories are echoed, some of them are old repositories and should be dropped. Drop them with the [all-projects_manage_staging_repos](https://ci.eclipse.org/glassfish/view/All%20Projects/job/all-projects_manage_staging_repos/) Jenkins job, with the DROP_REPOSITORIES action, so that only the newly staged repository remains.
6. If there's only one staged repository, push to Maven Central via the same Jenkins job [all-projects_3_staging-to-release](https://ci.eclipse.org/glassfish/view/All%20Projects/job/all-projects_3_staging-to-release/). This time with DRY_RUN disabled:
 * STAGING_DESC=org.glassfish.hk2:hk2 
 * DRY_RUN=false (checkbox not checked)
7. Create a release in Github based on the release tag created in step 1: https://github.com/eclipse-ee4j/glassfish-hk2/releases
8. Merge the release branch to master
9. Delete the release branch
10. Update the release record created in step 1 with more info, e.g. link to the release notes in Github

## Cancelling a started release

If you need to cancel a release at any point and clean all up, do the following if applicable:

* Delete the release branch and tag created in step 1: 
  * Branches: https://github.com/eclipse-ee4j/glassfish-hk2/branches
  * Tags: https://github.com/eclipse-ee4j/glassfish-hk2/tags
* Drop the staging repository created in step 1
  * run the [all-projects_manage_staging_repos](https://ci.eclipse.org/glassfish/view/All%20Projects/job/all-projects_manage_staging_repos/) Jenkins job with the DROP_REPOSITORIES action and REPOSITORY_IDS with the repository ID you can find in the console output of job from step 1 (search for "STAGING_REPO_ID")
  
