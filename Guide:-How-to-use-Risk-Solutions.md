# Risk Solutions
Risk Solutions represent a security capability that can be mapped to many requirements. 

## Overview
Risk Solutions should be a fundamental part of your security program on Paramify. They represent a security capability that your company either currently possesses, plans to implement, or does not yet have. Importantly, Risk Solutions are framework-agnostic, meaning they are not tied to any specific security control, but can be mixed and matched to satisfy controls from many frameworks. Instead of managing thousands of controls requirements, you can manage a few hundred Risk Solutions.

Paramify maintains a library of battle-tested Risk Solutions, audited and certified many times over. Depending on your license, you are welcome to use any solution as-is, customize it to your needs, or write your own.

## Creating a Risk Solution
To create a Risk Solution, navigate to the Risk Solutions search page and click on the "+ Risk Solution" button. Give the Risk Solution a name and optionally a family or subfamily. The family and subfamily fields are used to group Risk Solutions together for easier searching and filtering. After saving, you will be taken to the Risk Solution detail page, where you can add additional information.

* **Narrative**: The narrative is a brief, one-to-two-sentence statement explaining the capability. It should mention elements (using the "@") from your element library. It can also take advantage of dynamic template tags (using "#") to automatically populate information unique to a project. Each narrative is associated with a specific responsible role, which automatically populates applicable role fields within deliverables.
* **Implementation Status**: This field indicates whether the Risk Solution is currently in operation, planned for implementation, not implemented, or not applicable for some reason. For certain statuses, remarks are required to explain the status.
* **Main Component**: Within OSCAL documents, security capabilies are associated with a main component. By tying each Risk Solutions to a main component, you can establish grounds for inheriting capabilities from existing authorizations.

## Reviewing a Risk Solution
Reviewing Risk Solutions will be a common part of your workflow. GRC professionals may not be experts in every vertical, so it's essential to involve experts from across your organization. Solutions should be marked as "reviewed" when reviewed by owners, and if a Risk Solutions changes, it will return to an "unreviewed" status.

## Mapping Risk Solutions to Controls
Mapping Risk Solutions to control parts streamlines the management of requirment responses and reduces redundancy. To map a Risk Solution to a control, navigate to the Risk Solution detail page and click on the "Mappings" tab.

Risk Solutions can be mapped in three ways:
* **To a project requirement**: Risk Solutions can be mapped directly to specific requirement in a project.
* **To a source requirement**: Risk Solutions can be mapped generically to a source requirement, meaning it may or may not be applicable to a specific project. These mappings will inform the suggested risk solutions for any given control.
* **To a component or collection**: Risk Solutions can be mapped to a component or collection of components, meaning that Solution is only applicable when that component is in scope.