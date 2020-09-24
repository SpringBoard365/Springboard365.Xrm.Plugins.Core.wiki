# Welcome to the Springboard365.Xrm.Plugins.Core wiki!

## Installing Package from NuGet

![Install-Package Springboard365.Xrm.Plugins.Core](https://raw.githubusercontent.com/Davesmall28/DSmallWikiImages/master/InstallPackage_DSmall-Plugin-Core.png)

## Plugin Examples

### Entity Plugin

    public class PostContactCreate : EntityPlugin
    {
        public override void Execute(
            IOrganizationService organizationService,
            IPluginExecutionContext pluginExecutionContext,
            ITracingService tracingService,
            Entity targetEntity)
        {
        }
    }
---
### Plugin

    public class PostContactUpdate : Plugin
    {
        public override void Execute(
            IOrganizationService organizationService,
            IPluginExecutionContext pluginExecutionContext,
            ITracingService tracingService)
        {
        }
    }
---
### Merge Plugin

    public class PostContactMerge : MergePlugin
    {
        public override void Execute(
            IOrganizationService organizationService,
            IPluginExecutionContext pluginExecutionContext,
            ITracingService tracingService,
            EntityReference targetEntity,
            Guid subordinateId,
            Entity updateContent)
        {
        }
    }
---
### Set State Plugin

    public class PostContactSetState : SetStatePlugin
    {
        public abstract void Execute(
            IOrganizationService organizationService,
            IPluginExecutionContext pluginExecutionContext,
            ITracingService tracingService,
            EntityReference entityMoniker,
            OptionSetValue state,
            OptionSetValue status);
        {
        }
    }