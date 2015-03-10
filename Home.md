#Welcome to the DSmall.DynamicsCrm.Plugins.Core wiki!

##Installing Package from NuGet

> Hey
> hey
> hey
> hey

##Examples

###Entity Plugin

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
###Plugin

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
###Merge Plugin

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