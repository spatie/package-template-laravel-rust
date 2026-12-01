---
title: Usage
weight: 4
---

Register the provider and override package defaults in the application's configuration:

```rust
# #[tokio::main]
# async fn main() {
use laravel::{Application, config::Env};
use {{crate_import}}::{Config, Service, service_provider};

let app = Application::configure()
    .replace_env(Env::default())
    .with_providers(|providers| {
        providers.add(service_provider());
    })
    .with_config(|config, _| {
        config.set(Config { enabled: false });
    })
    .create();

assert!(!app.config().section::<Config>().enabled);
assert!(!app.resolve::<Service>().await.enabled);
# }
```

`replace_env(Env::default())` isolates the example from local environment files. A real application can use its normal environment loading.

`service_provider()` returns a native `ServiceProvider` built with `spatie_package_tools::Package`. Package defaults run before application overrides. The `Service` singleton reads the final settings when first resolved. Handlers can request it with `Inject<Service>`, and applications can replace it in `with_services` or use `app.swap` in tests.

The example has no database driver, migrations, commands, routes or views. Add only the setup your package needs; registration must not run installation tasks.
