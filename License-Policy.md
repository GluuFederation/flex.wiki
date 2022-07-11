# License Policy

Admin UI uses [licenseSpring](https://licensespring.com) platform to enforce licensing. The new customer can try Gluu Flex for 30 days by generating a trial license from Gluu public website. 

Once the customer is accustomed to working with Flex then can generate a Standard (Paid) Flex license from the Gluu website.

## Trial License Policy

To avoid misuse of the trial license we have defined the following policy.

![](https://github.com/duttarnab/test/blob/master/trial_license_flow_1.png?raw=true)

So as per the above sequence diagram user will not be allowed to generate the trial license from the Gluu website more than once by submitting the same details. 

And Admin UI also has validation to restrict its activation more than once with the trial license (see below sequence diagram).

![](https://github.com/duttarnab/test/blob/master/trial_license_flow_2.png?raw=true)

## Standard License Policy

The rules mentioned for Trial License will not be applicable to Standard License.