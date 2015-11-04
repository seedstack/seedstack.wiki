## Custom markup for Hugo

**Java class reference**

```html
{{< java "fully.qualified.classname" "optional-prefix" >}}
```

For instance, optional prefix can be `@` to display this character before an annotation class.

**Dependency**

```html
{{< dependency "org.seedstack.seed" "seed-core" >}}
```

**Callout**

```html
{{% callout info %}} ... {{% /callout %}}
{{% callout tips %}} ... {{% /callout %}}
{{% callout warning %}} ... {{% /callout %}}
```