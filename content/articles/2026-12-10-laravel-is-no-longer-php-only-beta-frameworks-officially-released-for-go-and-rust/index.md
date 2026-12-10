---
title: "Laravel Is No Longer PHP-Only: Beta Frameworks Officially Released for Go and Rust"
summary: "In early December 2026, the Laravel team announced the release of two new beta frameworks: Laravel Rust and Laravel Go. Both frameworks are designed to bring Laravel's philosophy and features, including routing, middleware, models, queues, durable workflows, authentication, and Inertia, to the Rust and Go ecosystems. According to Laravel creator Taylor Otwell, the languages were chosen for their speed and type safety, delivering a significant performance leap over Laravel PHP."
description: "In early December 2026, the Laravel team announced the release of two new beta frameworks: Laravel Rust and Laravel Go. Both frameworks are designed to bring Laravel's philosophy and features, including routing, middleware, models, queues, durable workflows, authentication, and Inertia, to the Rust and Go ecosystems. According to Laravel creator Taylor Otwell, the languages were chosen for their speed and type safety, delivering a significant performance leap over Laravel PHP."
categories: ["Laravel", "PHP", "Rust", "Go"]
tags: ["Frameworks", "Web Development"]
date: 2026-12-10T05:02:50+07:00
draft: false
---

In early December 2026, the Laravel team announced the release of two new beta frameworks: Laravel Rust and Laravel Go. Both frameworks are designed to bring Laravel's philosophy and features (such as routing, middleware, models, queues, durable workflows, authentication, and Inertia) to the Rust and Go ecosystems. According to Taylor Otwell, Laravel's creator, both languages were chosen for their speed and type safety, providing a significant performance leap over Laravel PHP. Laravel Rust and Go are built idiomatically for their respective languages (using Axum/Tokio for Rust and `net/http` and goroutines for Go) and are designed for the modern, increasingly AI-driven computing world, where “batteries-included” frameworks help coding agents and developers work faster.

> [!NOTE] Important: Traditional Laravel PHP is not being replaced. Otwell emphasized that Laravel PHP “isn’t going anywhere” and remains under active development. Laravel Go/Rust is only an expansion of Laravel's philosophy into new languages, not a port or rewrite of Laravel's core. This means the Laravel team will develop all three in parallel: PHP, Rust, and Go. Laravel Cloud, Laravel's cloud computing platform, now supports deploying Go and Rust applications alongside Rails, Django, Node, and PHP.

## Official Announcement and Key Features

The official Laravel documentation explains that Laravel Rust (released in beta on December 1, 2026) and Laravel Go (beta on December 2, 2026) offer a full feature set comparable to Laravel PHP. For example, the official blog describes Laravel Rust as “in beta, with routing, typed validation, models, queues, durable workflows, mail, broadcasting, and Inertia in idiomatic Rust.” Similarly, Laravel Go “brings routing, validation, models, queues, workflows, mail, and Inertia to Go's `net/http` and goroutines.” Both frameworks include built-in agent skills that guide AI coding agents toward writing idiomatic Laravel code.

As outlined in the blog post “Laravel Rust is here, and Laravel Cloud now runs your framework,” Laravel Rust is being developed as a complete, “batteries-included” web framework for Rust. Taylor Otwell and the Laravel team designed the Laravel Rust API from the ground up instead of directly copying Laravel PHP syntax. For example, database migrations are written as Rust files compiled into the application binary; form validation is described with attributed Rust structs; and the query builder uses column types verified by the compiler. Laravel Go is described as “100% idiomatic Go” without a third-party framework underneath. Every request runs in a separate goroutine, taking advantage of `net/http`'s clarity and Go's concurrency.

## Performance and Comparisons

Laravel's internal benchmarks show a substantial performance increase. On Laravel Cloud, Laravel Rust handles approximately **1,774 requests per second**, around 18 times higher than the approximately 97 requests per second for Laravel PHP running the same application. Laravel Rust also used approximately 4% CPU, compared with 52% for the PHP application at 50 requests per second. Laravel Go is also claimed to deliver an increase comparable to Rust, with Otwell calling it an “order-of-magnitude jump” over PHP. These gains reduce infrastructure costs and add headroom during traffic spikes. On the other hand, Rust build times are longer (several minutes) than PHP's approximately 30 seconds, while Go offers extremely fast compilation and small binary sizes.

Both frameworks integrate fully with the broader Laravel ecosystem. For example, Inertia.js and storage services such as databases, Redis, and S3 are supported in Laravel Rust and Go just as they are in Laravel PHP. Otwell emphasizes that Laravel Rust and Go ensure “the compiler checks every change before it runs,” meaning changes to code are checked for type and validity at compile time. At the same time, developers already familiar with Laravel should feel at home because routing, models, migration schemas, and interface composition use similar concepts.

## Laravel PHP Remains the Primary Choice

Taylor Otwell's open letter to the community confirms that Laravel PHP remains under full development. He wrote that Laravel PHP “isn't going anywhere” and is not in maintenance mode. Laravel PHP development will continue alongside new capabilities, including AI integrations and the latest agent kits. Laravel PHP also has a mature ecosystem with thousands of third-party packages, a large community, and millions of applications in production. In other words, the Go/Rust announcement does not mean Laravel is abandoning PHP; it means Laravel is expanding its language choices while continuing to support PHP. Laravel PHP developers can be confident that their preferred framework remains a priority for the Laravel team.

## Ecosystem Support and Third-Party Projects

Beyond the official frameworks from the Laravel team, the community has also produced several related initiatives. Goravel, for example, is a third-party Go framework inspired by Laravel, with similar syntax and structure, including facades and Artisan-like tools. Goravel is open source, has been maintained by the community since 2021, and has thousands of GitHub stars. Although it is not officially affiliated with Laravel, Goravel offers an alternative for Go developers who prefer Laravel patterns. In the Rust ecosystem, few frameworks are named Laravel besides the official one, since popular Rust frameworks generally include Axum, Actix, and Rocket, all of which can also run on Laravel Cloud. As of now, Laravel integration with Go and Rust is dominated by Laravel's official products and a few community tools.

> [!important] It is important to note that using Laravel Rust or Go means writing a new application in that language by rebuilding it, not running PHP code on Go or Rust. This differs from running separate Go/Rust services within a microservices architecture. Laravel Cloud makes multilingual integration easier: you can deploy Go/Rust backends alongside other web applications in a single project. However, there is no automatic migration mechanism from Laravel PHP to Laravel Go/Rust; PHP packages and plugins will not automatically work in Go or Rust. Developers need to relearn some APIs, even though many concepts are similar, and use the Go/Rust package ecosystems.

For example, teams can consider the following architectures:

- New monolith in Rust/Go: Build a completely new full-stack application in Laravel Rust/Go, use Inertia for a reactive frontend, and deploy a single binary on the server.
- Microservices: Write performance-critical parts, such as queues or heavy data processors, with Laravel Rust/Go as separate services while keeping the rest in Laravel PHP.
- Hybrid via Cloud: Deploy multiple repositories on Laravel Cloud, for example, one Laravel PHP repository and one Laravel Go repository, sharing a database or queue when necessary. In all cases, communication between services can use HTTP APIs, queues, or a shared database.

## Recommendations for Developers

For Laravel developers, this news opens new options. However, Laravel Rust and Go are still very new beta products, so bugs and gaps in documentation are possible. The Laravel team expects to reach stable releases within a few weeks, pending beta feedback. Before adopting them, consider the following:

- Use them for specific requirements: Laravel Rust/Go may offer performance advantages for critical applications that require high throughput or low latency, such as large-scale public APIs. Laravel PHP may be sufficient for standard projects.
- Learn the new features: Development differences include compilation, dependency management, and Rust/Go toolchains. Make sure the team is comfortable with these systems because the Rust/Go package ecosystems differ from Composer for PHP.
- Consider the ecosystem: Many popular Laravel PHP packages have no direct Rust/Go equivalents, so some integrations may need to be rebuilt.
- Follow development updates: Since these frameworks are still in beta, follow Laravel's weekly releases through the blog or GitHub to stay current with fixes and documentation.

Overall, the Laravel Rust/Go approach is better suited to “start new, build anew” than to migrating an existing application. In the future, large organizations beginning a transition from PHP may test Laravel Rust/Go as a full-stack Laravel platform. For PHP teams, this news can be viewed as a long-term strategic step to preserve Laravel's relevance in the AI era, not as a sign that Laravel is abandoning PHP.

## Conclusion

The official announcement of Laravel Rust and Laravel Go in December 2026 marks a major evolution: Laravel is no longer exclusive to PHP and is now bringing Laravel philosophy and conventions to Go and Rust. The information comes from Laravel's official blog and website: Taylor Otwell announced Laravel Rust/Go as their first betas, Laravel Cloud now supports deploying Go and Rust applications, and Otwell assured the community that Laravel PHP “isn't going anywhere.” Meanwhile, third-party ecosystems such as Goravel demonstrate community enthusiasm for applying Laravel-style patterns in Go. Developers are encouraged to review the official documentation and try these frameworks separately from existing production projects. Thus, although Laravel has expanded to Go and Rust, its core - the “batteries-included” philosophy - remains consistent and can now be used through different programming languages.

_References: Official Laravel documentation and blog (December 2026); Goravel website (a Go framework similar to Laravel)._
