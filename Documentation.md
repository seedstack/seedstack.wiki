## Custom markup for Hugo

**Java class reference**

```html
{{< java "fully.qualified.classname" "optional-prefix" >}}
```

For instance, optional prefix can be `@` to display this character before an annotation class.

**Dependency**

```html
{{< dependency g="org.seedstack.seed" a="seed-core" [v="2.1.0"] [s="test"]>}}
```

* The g (groupId) and a (artifactId) parameters are required. 
* The v (version) parameter is optional: if not provided a "$g.version" page parameter will be used if present. If not, the a "$g.version" global parameter will be used if present. If not the "PUT_LATEST_VERSION_HERE" string will
be displayed.
* The s (scope) parameter is optional. If not specified the compile scope is implied. Only test scope is supported at the moment.

**Callout**

```html
{{% callout info %}} ... {{% /callout %}}
{{% callout tips %}} ... {{% /callout %}}
{{% callout warning %}} ... {{% /callout %}}
```