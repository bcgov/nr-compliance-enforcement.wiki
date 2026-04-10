Our Current version of automapper (https://github.com/nartc/mapper) no longer appears to be updated regularly and as a result NestJS in backend and backend-cm could not be upgraded past version 10.

Any packages added to to either of these projects via npm will need to include the --legacy-peer-deps flag in order to be installed, however this does increase the risk of a package introducing a breaking change that will only be caught at run time.

In the long term it is recommended that we either:
* Write our own automapper to replace the current one
* Use a fork of the previous repository that might be maintained more frequently https://github.com/nestjsx/automapper and https://github.com/brdar/mapper-js/tree/main are the two main ones as of April 2026 however neither is widely adopted
* Hope that this PR is merged in: https://github.com/nartc/mapper/pull/627 and a new release is built, at that point the legacy-peer-deps flag could be removed.