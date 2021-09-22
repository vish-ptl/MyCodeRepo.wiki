On the POC side of things, here is my suggestion on how we should be handling POC's.
1. Know your customer (60-70% of the POC effort should go in this)
1. > > > > * > Who is the customer, What business they are into
> > > > * > 1. What is the problem they are trying to solve
> > > > * > 1. Understand their CI-CD environment, tool set involved
> > > > * > 1. Set the expectation with them on what we will do and how we will do, set the expectation on the timelines before hand
> > > > * > 1. Understand their security policies, restrictions, SOD etc
> > > > * > 1. Differentiate between POC & Actual implementation (POC is just a working instance on some K8s cluster to see the product working, not necessarily to make it work in customers environment. Actual Implementation of the product is where we make the product work in the customers environment, considering their different IT & Security policies)
1. Execute the POC
1. Execute exactly as what was said
1. KOTS based execution for POC
1. POC should not be a exercise of making our product work in their environment, rather it should be to track whether we meeting the expectations set
1. Track success
1. Convert the POC into a business deal

On the product side, here is a list of improvement areas (few of the below items are the ideas from others, but wanted to keep it here in the list to make it complete)
Product naming conventions & packaging. Naming / renaming of the product can't be done on the fly. There are quite a few in the product which refers to OES terminology, including documentation. If we rename it to ISD we need to plan such product transformation in a planned way, ie., attaching the product renaming to a release, so that the necessary documentation & product UI are all aligned to the new name.
Product is not self-intuitive, Self-navigable. Upon login we show the Dashboard (this should be set thru configuration, as to which user wants to see what page at login) and no user would have thought that creating a new application is a part of the product setup tab. Harness or other products makes the feature flow of their product so intuitive, I mean, when I login I get a list of applications I own, after creating a new application it prompts me to create pipelines, then prompts me to add integrations. With the latest marketing terminology, we are using the terms like ISD, Autopilot etc, the same should be reflected in the product.
Customers already feel lost using the product, and documentation is not at their rescue to help them out. If the product is self-navigable then hardly any user would feel the need of proper documentation. In such cases, documentation is required only if the user is stuck or needs some specific help. I don't mean, documentation is not required for a product.
Proper error messaging
UI not appealing enough. Though the current UI is much better than the one we used to release 3.3 or 3.4 timeframe, but the current UI is still not upto the mark with the products available in the market. Current UI gives the feel of using a desktop application, more than a browser based web application.
Remove the clutter of CLI based product configuration during installation, Split product installation & configuration as two different things. Installation should work seamlessly and basic minimum product functionality should work with vanila installation. Product configurations can be thru wizard based driven thru UI, post installation.
Basic minimum documentation should be a part of the product UI itself. With the current product UI, we have so much screen space being unused on every screen. Can we think of a way to add a basic product usage guide to be a part of the screens. This could be a turn on or off kind of feature.
Shift the focus on product stability from feature richness.
Product pillars (authentication, data security, RBAC, Self-service etc). Whether the product has 2 features of 20, the product should be built on top of these pillars.
Every input field in the product should have a help icon which should either describe the kind of value to be input to the field with examples OR should have link to the specific documentation page that describes about this field/feature
Till date we have only had a product usage guide, we need to have a product documentation in place. Product documentation should cover much more than tool usage guide (viz., Product intro, advantages, features, concepts, process flow, FAQs, installation, administration etc). Documentation should clearly define DO's-and-DONTs / FAQs.
Platform certification? We should certify that our product works with specific versions of redis, k8s, jenkins, jira etc. With every product release we should revisit this list and ensure it is up to date with the latest versions of the periphery tools