---
title: "Build and deploy with AWS SAM"
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

## Prepare the build

1. Open the app source at the version you intend to check. The separately accepted commit was [`8d52458`](https://github.com/HuynhHao080/aws-policy-assistant/commit/8d52458ca378d666d7d89ccf3c9820a2082e19f8). Use Python 3.12 to match the Lambda runtime and install the frontend dependencies from the lockfile. [Commands, Windows setup and reproduction requirements](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/reproducibility/README.md)
2. From the application root, run these commands after preparing the dependencies. Record the source revision and build outcome.

   ```powershell
   npm ci --prefix frontend --ignore-scripts
   npm run build --prefix frontend
   sam build --template-file template.yaml
   sam validate --lint --region ap-southeast-1
   ```

Check that `frontend/dist/index.html` references the generated JS and CSS in `frontend/dist/assets`. SAM writes the built template to `.aws-sam/build/template.yaml`. Record the commit and each command result so the Change Set can be traced back to the build.

## Review the deployment sequence

1. For an approved lab environment, check the account, Region, stack name and release artifact before preparing a CloudFormation Change Set. Stop if it would affect existing resources serving users.
2. Review the resources and permissions that would change. Compare the Change Set with the expected architecture, API route count and authorizer. Record the artifact version before any decision to execute.
3. When the stack completes, configure the frontend for the API and Cognito **in the same environment**, then publish to S3 and CloudFront within the approved scope.
4. Check the guest page and **`GET /health` returning HTTP 200 with `status=healthy`**. Use the section 5.5 labs to check sign-in, upload and PDF questions.

A build confirms that an artifact can be produced. See the [deployment records](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/DEPLOYMENT.md) for what was observed on AWS in each environment.

## Walk through a separate lab stack

1. Open the [AWS SAM template at the accepted commit](https://github.com/HuynhHao080/aws-policy-assistant/blob/8d52458ca378d666d7d89ccf3c9820a2082e19f8/template.yaml) and review its `Parameters`. Check `UseLegacyTableNames=false` for a new lab stack so its tables have separate names. Set `NotificationEmail` and `MonthlyBudgetUSD` for the lab. The text-PDF exercise uses source extraction, so Bedrock and Textract can stay disabled.
2. With an authorized lab account, open **CloudFormation → Change sets** and review the preview for the prepared deployment package. Check the template, permissions, parameters and resource list. A new lab stack should only add resources for that lab. The deployment operator applies the Change Set and follows **Events** until it completes.
3. Use that stack’s **Outputs** to configure the frontend using the table below. Open `FrontendUrl` and check the two routes in PowerShell. Use the `PolicyAssistantApiUrl` output of the same stack.


~~~powershell
$LabApi = (Read-Host 'PolicyAssistantApiUrl of the approved lab stack').TrimEnd('/')
curl.exe -i "$LabApi/health"
curl.exe -i "$LabApi/me"
~~~

Expect `/health` to return `200` with `status=healthy`. Without a signed-in session, `/me` returns `401`. Use section 5.5 to verify sign-in, PDF processing and citation navigation. [Read the preparation guide]({{< relref "/5-Workshop/5.2-Preparation" >}}) · [Read the SS1 deployment record](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/DEPLOYMENT.md)

## Before and after deployment

| Checkpoint | What to verify |
| --- | --- |
| Before applying the Change Set | Check its status and review additions, modifications, removals and replacements. Compare the stack, template, parameters and artifact version with the approved release. [AWS CloudFormation Change Sets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html) |
| After the stack completes | Open **CloudFormation → Stack info / Events** to verify status or read the failure reason. Compare **Outputs** with the frontend configuration for the same environment. |
| After opening the frontend | Check the guest page and `/health`. Verify sign-in, upload and PDF questions separately in section 5.5. |

Check `frontend/dist/config.json` before publication. The build copies `frontend/config.json` when present, so verify that the output does not point to an earlier environment.

| Frontend value | Source to check |
| --- | --- |
| `apiBase` | `PolicyAssistantApiUrl` output. Preserve the stage path, such as `/Prod/` when present. |
| `region`, `userPoolId`, `clientId` | The stack Region and the `UserPoolId` and `UserPoolClientId` outputs. |
| `authDomain` | The HTTPS `CognitoDomainUrl` output. |
| Site address and sign-in redirect | The `FrontendUrl` output and the allowed callback URL on that environment’s Cognito app client. |

[![CloudFormation shows UPDATE_COMPLETE for the SS1 stack](/aws-internship-worklog/images/policy-assistant/ss1-console/a1-stack-status.jpg)](/aws-internship-worklog/images/policy-assistant/ss1-console/a1-stack-status.jpg)

*This acceptance capture records the SS1 stack at UPDATE_COMPLETE. Section 5.8 covers functional evidence separately.*

[Next · Hands-on application labs]({{< relref "/5-Workshop/5.5-Exercises" >}})
