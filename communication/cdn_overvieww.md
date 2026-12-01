# Content Delivery Network (CDN)

## 1. Introduction

A Content Delivery Network (CDN) is a geographically distributed network of servers that delivers web content to users based on their location.

It improves website performance by reducing latency and distributing content across multiple servers.

A CDN stores cached copies of static resources such as:

- Images
- Videos
- CSS files
- JavaScript files
- HTML pages
- Documents

## 2. How CDN Works

1. A user requests content from a website.
2. The request is directed to a nearby CDN edge server.
3. The edge server checks whether the requested content is available in its cache.
4. If the content exists, it is delivered directly to the user.
5. If the content is unavailable, the CDN fetches it from the origin server.
6. The CDN delivers the content to the user and may cache it for future requests.

## 3. Important CDN Components

### Origin Server

The original server where website content is stored.

### Edge Server

A server located close to users that delivers cached content.

### Point of Presence (PoP)

A physical location containing CDN infrastructure and edge servers.

### Cache

A temporary storage location used to store frequently requested content.

## 4. Types of CDN

### Static CDN

Delivers static content such as images, CSS, JavaScript, and videos.

### Dynamic CDN

Uses techniques such as request optimization and intelligent routing to improve the delivery of dynamic content.

## 5. Benefits of CDN

- Reduces website loading time.
- Decreases latency.
- Reduces load on origin servers.
- Improves website availability.
- Handles high traffic efficiently.
- Provides additional protection against certain DDoS attacks.

## 6. Disadvantages

- CDN services may involve additional costs.
- Cache invalidation can be difficult.
- Incorrect caching may deliver outdated content.
- Configuration requires proper planning.

## 7. Popular CDN Providers

- Cloudflare
- Amazon CloudFront
- Akamai
- Fastly
- Google Cloud CDN
- Azure Front Door

## 8. Real-World Example

Suppose a website is hosted in India, but users access it from the United States and Europe.

Without a CDN, every user request may travel to the Indian origin server.

With a CDN, copies of static content are stored on edge servers in different geographical locations.

Users receive content from nearby servers, reducing latency.

## 9. CDN Caching Strategies

- Time To Live (TTL): Defines how long content remains cached.
- Cache Invalidation: Removes outdated content from caches.
- Cache-Control Headers: Define caching behavior.
- Cache Purging: Manually removes cached content.

## 10. Best Practices

- Configure appropriate cache expiration times.
- Use versioned filenames for static resources.
- Enable HTTPS.
- Monitor cache hit ratios.
- Avoid caching sensitive user-specific information.
- Configure cache invalidation properly.

## 11. Conclusion

A CDN improves website performance, availability, and scalability by delivering content through geographically distributed servers.

It is widely used by websites, streaming platforms, and e-commerce applications.
