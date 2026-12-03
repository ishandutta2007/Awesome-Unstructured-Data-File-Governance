# Awesome-Unstructured-Data-File-Governance

# Top URL & Traffic Routing Rules Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Redirects, Rewrites, Path Routing, Edge Rules, VCL-style Logic & Reverse-Proxy Configuration*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **URL & Traffic Routing Rules**. These systems decide how HTTP requests are matched, rewritten, redirected, cached, or forwarded based on path, host, headers, cookies, and other request attributes.

**Examples** include Cloudflare Page Rules, Fastly VCL, Akamai Property Manager, AWS CloudFront Functions, NGINX, Apache, Traefik, Caddy, Vercel Rewrites, and Netlify Redirects.

**Open-source emphasis**: Traffic routing is one of the strongest open-source domains. **NGINX**, **Caddy**, **Traefik**, **HAProxy**, **Envoy**, **Apache HTTP Server**, **OpenResty**, and **Kong** provide production-grade rule engines and reverse-proxy capabilities. This section is heavily expanded.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Page Rules / Rulesets, Fastly VCL, Akamai Property Manager](https://www.cloudflare.com/)**  
  Edge platforms with declarative and programmable routing—redirects, rewrites, header manipulation, caching, and request steering at global scale.

- **[AWS CloudFront Functions / Lambda@Edge, other cloud CDN rules](https://aws.amazon.com/cloudfront/)**  
  Cloud-native edge compute and rule engines for path-based routing, A/B logic, and request/response transforms close to users.

- **[Vercel Rewrites, Netlify Redirects](https://vercel.com/)**  
  Platform-native URL rules for JAMstack and frontend deployments—redirects, rewrites, and header configuration via config files.

- **[Other commercial CDN and edge rule platforms](https://www.fastly.com/)**  
  Additional property managers, edge workers, and traffic-steering products.

## Open-Source GitHub Projects

### Reverse Proxies & Web Servers (Core Routing Engines)

- **[NGINX](https://github.com/nginx/nginx)**  
  High-performance open web server and reverse proxy—location blocks, rewrites, redirects, upstreams, and extensive traffic-control directives.

- **[Caddy](https://github.com/caddyserver/caddy)**  
  Modern open web server with automatic HTTPS—simple Caddyfile routing, reverse_proxy, rewrites, and powerful matcher-based rules (Apache-2.0).

- **[Traefik](https://github.com/traefik/traefik)**  
  Cloud-native open reverse proxy and load balancer—dynamic routing from Docker/Kubernetes labels, middlewares, and rule-based routers.

- **[HAProxy](https://github.com/haproxy/haproxy)**  
  Open high-performance load balancer and proxy—ACLs, maps, path-based routing, and fine-grained traffic decisions.

- **[Apache HTTP Server](https://github.com/apache/httpd)**  
  Classic open web server—mod_rewrite, Alias, Redirect, and rich URL manipulation for long-standing production sites.

- **[Envoy](https://github.com/envoyproxy/envoy)**  
  Open edge and service proxy—advanced routing, filters, weighted clusters, and programmable traffic management (CNCF).

### Programmable / Scriptable Routing

- **[OpenResty](https://github.com/openresty/openresty)**  
  NGINX + Lua—scriptable request handling, dynamic routing, and complex edge logic while retaining NGINX performance.

- **[Kong](https://github.com/Kong/kong)**  
  Open API gateway built on OpenResty—declarative routes, plugins, and traffic policies for APIs and microservices.

- **[APISIX](https://github.com/apache/apisix)**  
  Open cloud-native API gateway—dynamic routing, plugins, and etcd-backed configuration (Apache-2.0).

- **[Tyk](https://github.com/TykTechnologies/tyk)**  
  Open API gateway—routes, middleware, and access policies with self-hosted and open-source cores.

### Lightweight & Specialized Routers

- **[Caddyfile / route matchers & plugins ecosystem](https://github.com/caddyserver/caddy)**  
  Matcher-based routing (path, header, query, etc.) that keeps complex rules readable and maintainable.

- **[Skipper](https://github.com/zalando/skipper)**  
  Open HTTP router used as Kubernetes ingress—filters, predicates, and programmable routing.

- **[Contour](https://github.com/projectcontour/contour)**  
  Open Kubernetes ingress controller built on Envoy—HTTPProxy CRDs for path and host routing.

- **[Ingress-NGINX](https://github.com/kubernetes/ingress-nginx)**  
  Widely used open Kubernetes ingress—annotations and rules that map paths and hosts to services.

### Additional Strong Open-Source Options

- **Simple static redirects/rewrites**: Caddy or NGINX config; or platform `_redirects`/`vercel.json` patterns mirrored locally.
- **Dynamic service discovery routing**: Traefik or Envoy.
- **API-centric routing + plugins**: Kong or Apache APISIX.
- **Maximum control at the edge**: OpenResty (Lua) or Envoy filters.
- **Composable stacks**: Caddy/NGINX/Traefik in front of apps; Envoy/APISIX for service mesh or gateway layers; GitOps for rule versioning.
- Commercial CDNs still lead for global Anycast, instant purge, and managed edge worker runtimes.

**Frameworks for building custom systems**:  
**Caddy** or **NGINX** for classic reverse-proxy rules; **Traefik** for container-native dynamic routing; **Envoy**/**APISIX**/**Kong** for advanced gateways; **OpenResty** when you need scriptable edge logic.  
Fully open URL and traffic routing is the default in self-hosted and cloud-native environments.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS/hosted or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Routing rules affect availability and security—test redirects for loops, preserve query strings when required, avoid open redirects, and version-control configuration. Misconfigured edge rules can take sites offline or leak internal paths.
- Open-source proxies give full control and auditability. CDN rule engines shift global distribution and DDoS absorption to the provider. Neither replaces careful change management for production traffic.

---

**Made for platform engineers, SREs, and developers who need precise, reliable URL and traffic routing.**  
Let's expand open routing and reverse-proxy tooling while recognizing the global edge footprint and managed rule runtimes of leading commercial CDN platforms.
