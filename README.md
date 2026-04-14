The CloudFormation provided by AWS for the Account Pool stack doesn't account for multiple deployments of Innovation Sandbox.
Most resources are namespaced except the SCPs created. I had success namespacing them as shown in the below diff.
I also added an Outputs section to the CloudFormation to output the entry OU ID, so I can provision the Account Pool stack and sandbox accounts in a single Terraform run.

```diff
-        "Name": "InnovationSandboxAwsNukeSupportedServicesScp",
+        "Name": {
+          "Fn::Join": [
+            "",
+            [
+              {
+                "Ref": "Namespace"
+              },
+              "_InnovationSandboxAwsNukeSupportedServicesScp"
+            ]
+          ]
+        },
...
-        "Name": "InnovationSandboxRestrictionsScp",
+        "Name": {
+          "Fn::Join": [
+            "",
+            [
+              {
+                "Ref": "Namespace"
+              },
+              "_InnovationSandboxRestrictionsScp"
+            ]
+          ]
+        },
...
-        "Name": "InnovationSandboxProtectISBResourcesScp",
+        "Name": {
+          "Fn::Join": [
+            "",
+            [
+              {
+                "Ref": "Namespace"
+              },
+              "_InnovationSandboxProtectISBResourcesScp"
+            ]
+          ]
+        },
...
-        "Name": "InnovationSandboxLimitRegionsScp",
+        "Name": {
+          "Fn::Join": [
+            "",
+            [
+              {
+                "Ref": "Namespace"
+              },
+              "_InnovationSandboxLimitRegionsScp"
+            ]
+          ]
+        },
...
-        "Name": "InnovationSandboxWriteProtectionScp",
+        "Name": {
+          "Fn::Join": [
+            "",
+            [
+              {
+                "Ref": "Namespace"
+              },
+              "_InnovationSandboxWriteProtectionScp"
+            ]
+          ]
+        },
...
+  "Outputs": {
+    "EntryOu": {
+      "Description": "OU for new accounts",
+      "Value": { "Fn::GetAtt": ["EntryOu", "Id"] }
+    }
+  },
```
