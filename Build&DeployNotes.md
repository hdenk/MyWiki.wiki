# Build&DeployNotes

## Sonstiges

*Private Artefact-Repositories using lein-wagon*

Projects that depend on dependencies that aren’t available in public repositories can deploy them to private repositories. The easiest way to do this is using a private S3 bucket with the [s3-wagon-private](http://github.com/technomancy/s3-wagon-private) Leiningen plugin.

*Do not use version ranges in project.clj*

[Do not use version ranges in project.clj](http://nelsonmorris.net/2012/07/31/do-not-use-version-ranges-in-project-clj.html)