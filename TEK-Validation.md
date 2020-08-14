Temporary Exposure Keys (TEK's) are submitted by the client device (iOS/Android phone) via the submission service.

Constraints maintained as enviroment variables which are present as secrets in the Vault /cwa-server/submission

The constraints put on submitted TEK's are as follows;
* Each TEK represents a date (e.g. 2nd July 2020)
* More than one TEK per day may be submitted, these will have their rolling period's combined
* The total combined rolling period for a single TEK cannot exceed 144
* A single payload might exceed 14 TEK's as TEK's of today may be included


The validation is located here:
[../services/submission/validation/ValidSubmissionPayload.java](https://github.com/corona-warn-app/cwa-server/blob/master/services/submission/src/main/java/app/coronawarn/server/services/submission/validation/ValidSubmissionPayload.java)


`public SubmissionPayloadValidator(SubmissionServiceConfig submissionServiceConfig) {..}`
Validation is performed on the maximum number of keys submitted

`private boolean checkKeyCollectionSize(List<TemporaryExposureKey> exposureKeys, ConstraintValidatorContext validatorContext) {..}`
check the rolling period of a TEK to ensure it is inside the correct range

`private boolean checkUniqueStartIntervalNumbers(List<TemporaryExposureKey> exposureKeys, ConstraintValidatorContext validatorContext) {..}`
check if a TEK already exists

`private boolean checkDuplicateStartIntervalNumberLimit(List<TemporaryExposureKey> exposureKeys, ConstraintValidatorContext validatorContext) {..}`
check if two matching TEK's combined contain more the maximum rolling period

For TEK's with the totalcombined unique start intervals for TEK's




