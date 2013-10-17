These are just random 'notes' I want to keep so I don't forget.

* ClassName and ClassFile domain objects should be used everywhere throughout the project. There are places where qualified class names are passed as strings and class files are passed as Files. (DONE)
* Types should be reviewed and the @ThreadSafe and @NotThreadSafe annotations should be applied where appropriate.
* The UIs should probably be in separate projects and the 'core' should only contain the services. (DONE)
* There should probably be a SourceFile domain object. (DONE)
* I should create separate projects for the UIs and deploy the core 'services' as a standalone lib. (DONE)
* The resolvers should probably receive a Set<Jar> libs as arguments instead of using 'global' project property definition. (DONE)
* The API builder should use less magic strings as changing the context now can be tricky. I have no idea how to do that AND still use spring contexts though ... (DONE (`Settings` enum and `Components` enum now used to access context without magic strings))