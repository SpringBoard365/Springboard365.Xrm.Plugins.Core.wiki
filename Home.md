#Welcome to the DSmall.DynamicsCrm.Plugins.Core wiki!

##Installing Package from NuGet

![Install-Package DSmall.DynamicsCrm.Plugins.Core](https://raw.githubusercontent.com/Davesmall28/DSmall.DynamicsCrm.Plugins.Core/master/DSmall.DynamicsCrm.Plugins.Core/Nuget/packageImage.png?token=ACdDGziyj8-Qpbl1lVF-_HYCtv_2ZaWEks5VQPynwA%3D%3D)
##Plugin Examples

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