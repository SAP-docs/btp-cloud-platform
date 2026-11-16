<!-- loio557ec3adc3174ed4914ec9d6d13487cf -->

# Regions for the Kyma Environment

To work with the Kyma environment, you must specify the region for both your subaccount and the cluster.



> ### Note:  
> In Kyma, the ingress and egress IP addresses are independent of the subaccount region. For more information, see [Ingress and Egress IP Addresses](../50-administration-and-ops/ingress-and-egress-ip-addresses-4d6a98c.md).



## Subaccount Regions

When you create a subaccount, choose one of the regions listed in the following table.

**Subaccount Regions for Kyma**


<table>
<tr>
<th valign="top">

Global Account Type

</th>
<th valign="top">

Region

</th>
<th valign="top">

IaaS Provider

</th>
<th valign="top">

Technical Key

</th>
<th valign="top">

Region Name

</th>
<th valign="top">

Plan ID

</th>
</tr>
<tr>
<td valign="top">

Enterprise account

Partner Test, Demo, and Development account

Trial account \(available only on request; for more information, see [Getting Started with a Trial Kyma Runtime Instance](../20-getting-started/getting-started-with-a-trial-kyma-runtime-instance-ccb83c7.md)\)

</td>
<td valign="top">

ap21

</td>
<td valign="top">

Microsoft Azure

</td>
<td valign="top">

cf-ap21

</td>
<td valign="top">

Singapore

</td>
<td valign="top">

`azure`

`azure_lite`

`trial`

`build-runtime-azure`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

Partner Test, Demo, and Development account

</td>
<td valign="top">

us20

</td>
<td valign="top">

Microsoft Azure

</td>
<td valign="top">

cf-us20

</td>
<td valign="top">

US West \(WA\)

</td>
<td valign="top">

`azure`

`azure_lite`

`build-runtime-azure`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

Partner Test, Demo, and Development account

</td>
<td valign="top">

jp20

</td>
<td valign="top">

Microsoft Azure

</td>
<td valign="top">

cf-jp20

</td>
<td valign="top">

Japan \(Tokyo\)

</td>
<td valign="top">

`azure`

`azure_lite`

`build-runtime-azure`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

Partner Test, Demo, and Development account

</td>
<td valign="top">

us21

</td>
<td valign="top">

Microsoft Azure

</td>
<td valign="top">

cf-us21

</td>
<td valign="top">

US East \(VA\)

</td>
<td valign="top">

`azure`

`azure_lite`

`build-runtime-azure`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

Partner Test, Demo, and Development account

</td>
<td valign="top">

us22

</td>
<td valign="top">

Microsoft Azure

</td>
<td valign="top">

cf-us22

</td>
<td valign="top">

US East 2 \(VA\)

</td>
<td valign="top">

`azure`

`azure_lite`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

Partner Test, Demo, and Development account

</td>
<td valign="top">

eu20

</td>
<td valign="top">

Microsoft Azure

</td>
<td valign="top">

cf-eu20

</td>
<td valign="top">

Europe \(Netherlands\)

</td>
<td valign="top">

`azure`

`azure_lite`

`build-runtime-azure`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

Partner Test, Demo, and Development account

</td>
<td valign="top">

eu22

</td>
<td valign="top">

Microsoft Azure

</td>
<td valign="top">

cf-eu22

</td>
<td valign="top">

Europe \(Frankfurt\)

</td>
<td valign="top">

`azure`

`azure_lite`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

Partner Test, Demo, and Development account

</td>
<td valign="top">

uk20

</td>
<td valign="top">

Microsoft Azure

</td>
<td valign="top">

cf-uk20

</td>
<td valign="top">

UK South \(London\)

</td>
<td valign="top">

`azure`

`azure_lite`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

Partner Test, Demo, and Development account

</td>
<td valign="top">

ap20

</td>
<td valign="top">

Microsoft Azure

</td>
<td valign="top">

cf-ap20

</td>
<td valign="top">

Australia \(Sydney\)

</td>
<td valign="top">

`azure`

`azure_lite`

`build-runtime-azure`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

Partner Test, Demo, and Development account

</td>
<td valign="top">

br20

</td>
<td valign="top">

Microsoft Azure

</td>
<td valign="top">

cf-br20

</td>
<td valign="top">

Brazil \(São Paulo\)

</td>
<td valign="top">

`azure`

`azure_lite`

`build-runtime-azure`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

Partner Test, Demo, and Development account

</td>
<td valign="top">

ca20

</td>
<td valign="top">

Microsoft Azure

</td>
<td valign="top">

cf-ca20

</td>
<td valign="top">

Canada \(Toronto\)

</td>
<td valign="top">

`azure`

`azure_lite`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

ch20

</td>
<td valign="top">

Microsoft Azure

</td>
<td valign="top">

cf-ch20

</td>
<td valign="top">

Switzerland \(Zurich\) EU Access

</td>
<td valign="top">

`azure`

The only available cluster region is Switzerland \(Zurich\) \(`switzerlandnorth`\). See [Cluster Regions](regions-for-the-kyma-environment-557ec3a.md#loio557ec3adc3174ed4914ec9d6d13487cf__section_uqf_2sl_wlb).

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

cn20

</td>
<td valign="top">

Microsoft Azure

</td>
<td valign="top">

cf-cn20

</td>
<td valign="top">

China \(North 3\)

</td>
<td valign="top">

`azure` 

The only available cluster region is China \(North 3\) \(`chinanorth3`\). See [Cluster Regions](regions-for-the-kyma-environment-557ec3a.md#loio557ec3adc3174ed4914ec9d6d13487cf__section_uqf_2sl_wlb).

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

Trial account \(available only on request; for more information, see [Getting Started with a Trial Kyma Runtime Instance](../20-getting-started/getting-started-with-a-trial-kyma-runtime-instance-ccb83c7.md)\)

</td>
<td valign="top">

us10

</td>
<td valign="top">

Amazon Web Services

</td>
<td valign="top">

cf-us10

</td>
<td valign="top">

US East \(VA\)

</td>
<td valign="top">

`aws`

`trial`

`build-runtime-aws`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

Trial account \(available only on request; for more information, see [Getting Started with a Trial Kyma Runtime Instance](../20-getting-started/getting-started-with-a-trial-kyma-runtime-instance-ccb83c7.md)\)

</td>
<td valign="top">

eu10

</td>
<td valign="top">

Amazon Web Services

</td>
<td valign="top">

cf-eu10

</td>
<td valign="top">

Europe \(Frankfurt\)

</td>
<td valign="top">

`aws`

`trial`

`build-runtime-aws`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

eu11

</td>
<td valign="top">

Amazon Web Services

</td>
<td valign="top">

cf-eu11

</td>
<td valign="top">

Europe \(Frankfurt\) EU Access

</td>
<td valign="top">

`aws`

`build-runtime-aws`

The only available cluster region is Europe \(Frankfurt\) \(`eu-central-1`\). See [Cluster Regions](regions-for-the-kyma-environment-557ec3a.md#loio557ec3adc3174ed4914ec9d6d13487cf__section_uqf_2sl_wlb).

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

eu13

</td>
<td valign="top">

Amazon Web Services

</td>
<td valign="top">

cf-eu13

</td>
<td valign="top">

Europe \(Milan\)

</td>
<td valign="top">

`aws` 

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

br10

</td>
<td valign="top">

Amazon Web Services

</td>
<td valign="top">

cf-br10

</td>
<td valign="top">

Brazil \(São Paulo\)

</td>
<td valign="top">

`aws`

`build-runtime-aws`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

jp10

</td>
<td valign="top">

Amazon Web Services

</td>
<td valign="top">

cf-jp10

</td>
<td valign="top">

Japan \(Tokyo\)

</td>
<td valign="top">

`aws`

`build-runtime-aws`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

ca10

</td>
<td valign="top">

Amazon Web Services

</td>
<td valign="top">

cf-ca10

</td>
<td valign="top">

Canada \(Montreal\)

</td>
<td valign="top">

`aws`

`build-runtime-aws`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

ap12

</td>
<td valign="top">

Amazon Web Services

</td>
<td valign="top">

cf-ap12

</td>
<td valign="top">

South Korea \(Seoul\)

</td>
<td valign="top">

`aws` 

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

ap10

</td>
<td valign="top">

Amazon Web Services

</td>
<td valign="top">

cf-ap10

</td>
<td valign="top">

Australia \(Sydney\)

</td>
<td valign="top">

`aws`

`build-runtime-aws`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

ap11

</td>
<td valign="top">

Amazon Web Services

</td>
<td valign="top">

cf-ap11

</td>
<td valign="top">

Singapore

</td>
<td valign="top">

`aws`

`build-runtime-aws`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

us11

</td>
<td valign="top">

Amazon Web Services

</td>
<td valign="top">

cf-us11

</td>
<td valign="top">

US West \(Oregon\)

</td>
<td valign="top">

`aws` 

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

us30

</td>
<td valign="top">

Google Cloud

</td>
<td valign="top">

cf-us30

</td>
<td valign="top">

US Central \(IA\)

</td>
<td valign="top">

`gcp`

`build-runtime-gcp`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

eu30

</td>
<td valign="top">

Google Cloud

</td>
<td valign="top">

cf-eu30

</td>
<td valign="top">

Europe \(Frankfurt\)

</td>
<td valign="top">

`gcp`

`build-runtime-gcp`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

eu31

</td>
<td valign="top">

Google Cloud

</td>
<td valign="top">

cf-eu31

</td>
<td valign="top">

Europe \(Netherlands\)

</td>
<td valign="top">

`gcp` 

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

in30

</td>
<td valign="top">

Google Cloud

</td>
<td valign="top">

cf-in30

</td>
<td valign="top">

India \(Mumbai\)

</td>
<td valign="top">

`gcp`

`build-runtime-gcp`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

in31

</td>
<td valign="top">

Google Cloud

</td>
<td valign="top">

cf-in31

</td>
<td valign="top">

India \(Delhi\)

</td>
<td valign="top">

`gcp` 

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

jp30

</td>
<td valign="top">

Google Cloud

</td>
<td valign="top">

cf-jp30

</td>
<td valign="top">

Japan \(Osaka\)

</td>
<td valign="top">

`gcp` 

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

jp31

</td>
<td valign="top">

Google Cloud

</td>
<td valign="top">

cf-jp31

</td>
<td valign="top">

Japan \(Tokyo\)

</td>
<td valign="top">

`gcp` 

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

sa30

</td>
<td valign="top">

Google Cloud

</td>
<td valign="top">

cf-sa30

</td>
<td valign="top">

KSA \(Dammam\) GCP public sector

</td>
<td valign="top">

`gcp` 

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

sa31

</td>
<td valign="top">

Google Cloud

</td>
<td valign="top">

cf-sa31

</td>
<td valign="top">

KSA \(Dammam\)

</td>
<td valign="top">

`gcp` 

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

il30

</td>
<td valign="top">

Google Cloud

</td>
<td valign="top">

cf-il30

</td>
<td valign="top">

Israel \(Tel Aviv\)

</td>
<td valign="top">

`gcp` 

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

br30

</td>
<td valign="top">

Google Cloud

</td>
<td valign="top">

cf-br30

</td>
<td valign="top">

Brazil \(São Paulo\)

</td>
<td valign="top">

`gcp` 

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

ap30

</td>
<td valign="top">

Google Cloud

</td>
<td valign="top">

cf-ap30

</td>
<td valign="top">

Australia \(Sydney\)

</td>
<td valign="top">

`gcp`

`build-runtime-gcp`

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

ap31

</td>
<td valign="top">

Google Cloud

</td>
<td valign="top">

cf-ap31

</td>
<td valign="top">

Singapore \(Jurong West\)

</td>
<td valign="top">

`gcp` 

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

eu01

</td>
<td valign="top">

SAP Cloud Infrastructure

</td>
<td valign="top">

cf-eu01

</td>
<td valign="top">

Europe \(Frankfurt\) EU Access

</td>
<td valign="top">

`sap-converged-cloud` available in the Germany \(Frankfurt\) \(`eu-de-2`\) region

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

eu02

</td>
<td valign="top">

SAP Cloud Infrastructure

</td>
<td valign="top">

cf-eu02

</td>
<td valign="top">

Europe \(Rot\) EU Access

</td>
<td valign="top">

`sap-converged-cloud` available in the Germany \(Rot\) \(`eu-de-1`\) region

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

ap01

</td>
<td valign="top">

SAP Cloud Infrastructure

</td>
<td valign="top">

cf-ap01

</td>
<td valign="top">

Australia \(Sydney\)

</td>
<td valign="top">

`sap-converged-cloud` available in the Australia \(Sydney\) \(`ap-au-1`\) region

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

ae01

</td>
<td valign="top">

SAP Cloud Infrastructure

</td>
<td valign="top">

cf-ae01

</td>
<td valign="top">

UAE \(Dubai\)

</td>
<td valign="top">

`sap-converged-cloud` available in the UAE \(Dubai\) \(`ap-ae-1`\) region

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

us01

</td>
<td valign="top">

SAP Cloud Infrastructure

</td>
<td valign="top">

cf-us01

</td>
<td valign="top">

US East \(Sterling\)

</td>
<td valign="top">

`sap-converged-cloud` available in the US East \(Sterling\) \(`na-us-1`\) region

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

us02

</td>
<td valign="top">

SAP Cloud Infrastructure

</td>
<td valign="top">

cf-us02

</td>
<td valign="top">

US West \(Colorado\)

</td>
<td valign="top">

`sap-converged-cloud` available in the US West \(Colorado\) \(`na-us-2`\) region

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

jp01

</td>
<td valign="top">

SAP Cloud Infrastructure

</td>
<td valign="top">

cf-jp01

</td>
<td valign="top">

Japan \(Tokyo\)

</td>
<td valign="top">

`sap-converged-cloud` available in the Japan \(Tokyo\) \(`ap-jp-1`\) region

</td>
</tr>
<tr>
<td valign="top">

Enterprise account

</td>
<td valign="top">

cn40

</td>
<td valign="top">

Alibaba Cloud

</td>
<td valign="top">

cf-cn40

</td>
<td valign="top">

China \(Shanghai\)

</td>
<td valign="top">

`alicloud` 

</td>
</tr>
</table>



<a name="loio557ec3adc3174ed4914ec9d6d13487cf__section_uqf_2sl_wlb"/>

## Cluster Regions

When you enable a Kyma environment for a given subaccount, you must select a service plan and region for your cluster. The available regions vary by IaaS provider and service plan. By default, any cluster region can be used with any subaccount region within a service plan. Exceptions are noted in the Subaccount Regions table. To see the supported regions for specific service plans, expand the table for your preferred IaaS provider.



### Microsoft Azure

The following regions are available with these service plans:

-   Standard: Microsoft Azure \(`azure`\)
-   Kyma Test Demo and Development \(Azure Lite\) \(`azure_lite`\)
-   Build Runtime: Microsoft Azure \(`build-runtime-azure`\)

**Microsoft Azure Cluster Regions**


<table>
<tr>
<th valign="top">

Region

</th>
<th valign="top">

Region Name

</th>
<th valign="top">

Azure Subaccount Regions

</th>
</tr>
<tr>
<td valign="top">

`centralus`

</td>
<td valign="top">

US Central \(IA\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`eastus`

</td>
<td valign="top">

US East \(VA\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`eastus2`

</td>
<td valign="top">

US East 2 \(VA\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`westus2`

</td>
<td valign="top">

US West \(WA\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`northeurope`

</td>
<td valign="top">

North EU \(Ireland\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`uksouth`

</td>
<td valign="top">

UK South \(London\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`germanywestcentral`

</td>
<td valign="top">

Europe \(Frankfurt\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`switzerlandnorth` \(not available with the `azure_lite` plan\)

</td>
<td valign="top">

Switzerland \(Zurich\)

</td>
<td valign="top">

ch20 only

</td>
</tr>
<tr>
<td valign="top">

`westeurope`

</td>
<td valign="top">

Europe \(Netherlands\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`southeastasia`

</td>
<td valign="top">

Singapore

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`australiaeast`

</td>
<td valign="top">

Australia \(Sydney\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`japaneast`

</td>
<td valign="top">

Japan \(Tokyo\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`brazilsouth`

</td>
<td valign="top">

Brazil \(São Paulo\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`canadacentral`

</td>
<td valign="top">

Canada \(Toronto\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`chinanorth3` 

</td>
<td valign="top">

China \(North 3\)

</td>
<td valign="top">

cn20 only

</td>
</tr>
</table>



### Amazon Web Services

The following regions are available with these service plans:

-   Standard: Amazon Web Services \(`aws`\)
-   Build Runtime: Amazon Web Services \(`build-runtime-aws`\)

**AWS Cluster Regions**


<table>
<tr>
<th valign="top">

Region

</th>
<th valign="top">

Region Name

</th>
<th valign="top">

AWS Subaccount Regions

</th>
</tr>
<tr>
<td valign="top">

`eu-central-1`

</td>
<td valign="top">

Europe \(Frankfurt\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`eu-west-2`

</td>
<td valign="top">

Europe \(London\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`eu-south-1`

</td>
<td valign="top">

Europe \(Milan\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`ca-central-1`

</td>
<td valign="top">

Canada \(Montreal\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`sa-east-1`

</td>
<td valign="top">

Brazil \(São Paulo\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`us-east-1`

</td>
<td valign="top">

US East \(VA\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`ap-northeast-1`

</td>
<td valign="top">

Japan \(Tokyo\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`ap-northeast-2`

</td>
<td valign="top">

South Korea \(Seoul\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`ap-south-1`

</td>
<td valign="top">

India \(Mumbai\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`ap-southeast-1`

</td>
<td valign="top">

Singapore

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`ap-southeast-2`

</td>
<td valign="top">

Australia \(Sydney\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`us-west-2`

</td>
<td valign="top">

US West \(Oregon\)

</td>
<td valign="top">

All

</td>
</tr>
</table>

The following regions are available with the trial \(`trial`\) plan.

**AWS Trial Cluster Regions**


<table>
<tr>
<th valign="top">

Region

</th>
<th valign="top">

Region Name

</th>
<th valign="top">

AWS Subaccount Regions

</th>
</tr>
<tr>
<td valign="top">

`eu-central-1`

</td>
<td valign="top">

Europe \(Frankfurt\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`us-east-1`

</td>
<td valign="top">

US East \(VA\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`ap-southeast-1`

</td>
<td valign="top">

Singapore

</td>
<td valign="top">

All

</td>
</tr>
</table>



### Google Cloud

The following regions are available with these service plans:

-   Standard: Google Cloud \(`gcp`\)
-   Build Runtime: Google Cloud \(`build-runtime-gcp`\)

**Google Cloud Cluster Regions**


<table>
<tr>
<th valign="top">

Region

</th>
<th valign="top">

Region Name

</th>
<th valign="top">

GCP Subaccount Regions

</th>
</tr>
<tr>
<td valign="top">

`europe-west3`

</td>
<td valign="top">

Europe \(Frankfurt\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`europe-west4`

</td>
<td valign="top">

Europe \(Netherlands\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`us-central1`

</td>
<td valign="top">

US Central \(IA\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`asia-south1`

</td>
<td valign="top">

India \(Mumbai\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`asia-south2`

</td>
<td valign="top">

India \(Delhi\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`asia-northeast2`

</td>
<td valign="top">

Japan \(Osaka\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`me-central2`

</td>
<td valign="top">

KSA \(Dammam\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`me-west1`

</td>
<td valign="top">

Israel \(Tel Aviv\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`australia-southeast1`

</td>
<td valign="top">

Australia \(Sydney\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`southamerica-east1`

</td>
<td valign="top">

Brazil \(São Paulo\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`asia-northeast1`

</td>
<td valign="top">

Japan \(Tokyo\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`asia-southeast1`

</td>
<td valign="top">

Singapore \(Jurong West\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`us-west1`

</td>
<td valign="top">

North America \(Oregon\)

</td>
<td valign="top">

All

</td>
</tr>
<tr>
<td valign="top">

`us-east4`

</td>
<td valign="top">

North America \(Virginia\)

</td>
<td valign="top">

All

</td>
</tr>
</table>



### SAP Cloud Infrastructure

The following regions are available with the SAP Cloud Infrastructure \(`sap-converged-cloud`\) plan.

**SAP Cloud Infrastructure Cluster Regions**


<table>
<tr>
<th valign="top">

Region

</th>
<th valign="top">

Region Name

</th>
<th valign="top">

SAP Cloud Infrastructure Subaccount Regions

</th>
</tr>
<tr>
<td valign="top">

`eu-de-1`

</td>
<td valign="top">

Germany \(Rot\)

</td>
<td valign="top">

eu02

</td>
</tr>
<tr>
<td valign="top">

`eu-de-2`

</td>
<td valign="top">

Germany \(Frankfurt\)

</td>
<td valign="top">

eu01

</td>
</tr>
<tr>
<td valign="top">

`na-us-1`

</td>
<td valign="top">

US East \(Sterling\)

</td>
<td valign="top">

us01

</td>
</tr>
<tr>
<td valign="top">

`na-us-2`

</td>
<td valign="top">

US West \(Colorado\)

</td>
<td valign="top">

us02

</td>
</tr>
<tr>
<td valign="top">

`ap-au-1`

</td>
<td valign="top">

Australia \(Sydney\)

</td>
<td valign="top">

ap01

</td>
</tr>
<tr>
<td valign="top">

`ap-jp-1`

</td>
<td valign="top">

Japan \(Tokyo\)

</td>
<td valign="top">

jp01

</td>
</tr>
<tr>
<td valign="top">

`ap-ae-1`

</td>
<td valign="top">

UAE \(Dubai\)

</td>
<td valign="top">

ae01

</td>
</tr>
</table>



### Alibaba Cloud

The following region is available with the Alibaba Cloud \(`alicloud`\) plan.

**Alibaba Cloud Cluster Regions**


<table>
<tr>
<th valign="top">

Region

</th>
<th valign="top">

Region Name

</th>
<th valign="top">

Alibaba Cloud Subaccount Regions

</th>
</tr>
<tr>
<td valign="top">

`cn-shanghai`

</td>
<td valign="top">

China \(Shanghai\)

</td>
<td valign="top">

cn40

</td>
</tr>
</table>



<a name="loio557ec3adc3174ed4914ec9d6d13487cf__section_krh_1rd_nzb"/>

## Load Balancers

Depending on the IaaS provider, the following load balancers are provisioned by default:

**Default Load Balancers**


<table>
<tr>
<th valign="top">

IaaS Provider

</th>
<th valign="top">

Default Load Balancer

</th>
</tr>
<tr>
<td valign="top">

Microsoft Azure

</td>
<td valign="top">

Standard

</td>
</tr>
<tr>
<td valign="top">

Amazon Web Services

</td>
<td valign="top">

Classic Network Load Balancer

</td>
</tr>
<tr>
<td valign="top">

Google Cloud

</td>
<td valign="top">

External passthrough Network Load Balancer

</td>
</tr>
</table>

For more information about the load balancers and their features, see the official documentation of the respective IaaS provider.

**Related Information**  


[Creating Kyma Instances](../50-administration-and-ops/creating-kyma-instances-09dd313.md "Set up a Kubernetes cluster with Kyma runtime on SAP platform and use it to build applications and extensions to your SAP and third-party solutions. You can create one or multiple Kyma clusters in a single SAP BTP subaccount.")

[Available Plans in the Kyma Environment](../50-administration-and-ops/available-plans-in-the-kyma-environment-befe01d.md "Depending on your global account type, you have access to a different service plan that specifies the cluster parameters for the Kyma environment.")

[Provisioning and Updating Parameters in the Kyma Environment](../50-administration-and-ops/provisioning-and-updating-parameters-in-the-kyma-environment-e2e13bf.md "When creating a Kyma cluster, you can configure various parameters to adjust it to your specific needs.")

