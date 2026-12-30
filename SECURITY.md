# Security policy

## Supported versions

Only the latest commit on the `main` branch receives security fixes. Update to it before you report a problem.

## Reporting a vulnerability

Do not open a public issue, a discussion or a pull request for a vulnerability.

Report it privately through GitHub: open the **Security** tab of this repository and choose
**Report a vulnerability** (or go to
<https://github.com/lazize/validate-policy/security/advisories/new>). Only the maintainer can
read the report.

Include:

- the component (the Lambda function or the CloudFormation template) and the commit;
- what an attacker can do, and what access or position they need;
- the steps to reproduce it, or a proof of concept;
- your suggested fix, if you have one.

Use example values instead of real account IDs, resource IDs and log lines.

## What to expect

This is a personal project maintained in spare time, so the answers are best effort. You can
expect an acknowledgement within 7 days. The maintainer then confirms whether the report is a
vulnerability, agrees with you on a disclosure date, and publishes a fix and a GitHub security
advisory that credits you, unless you prefer to stay anonymous.

## Scope

In scope: the Lambda code and the CloudFormation template in this repository.

Out of scope: the configuration of a deployed function (its environment variables), the AWS
services themselves, and findings that need administrator access to the AWS account where the
solution runs. Report a vulnerability in an AWS service to
[AWS](https://aws.amazon.com/security/vulnerability-reporting/).
