# CDN Management Cheat Sheet

Comprehensive guide for CDN management, covering CloudFront, CloudFlare, edge caching, performance optimization, and production-ready content delivery strategies.

---

## Table of Contents
- [Basic Concepts](#basic-concepts)
- [CloudFront Management](#cloudfront-management)
- [CloudFlare Configuration](#cloudflare-configuration)
- [Edge Caching Strategies](#edge-caching-strategies)
- [Performance Optimization](#performance-optimization)
- [Security Configuration](#security-configuration)
- [Monitoring & Analytics](#monitoring--analytics)
- [Cost Optimization](#cost-optimization)
- [Troubleshooting](#troubleshooting)
- [Production Patterns](#production-patterns)

---

## Basic Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| Origin Server | Source of content | Web server, S3 bucket |
| Edge Location | Geographically distributed cache | POP (Point of Presence) |
| Cache Hit Ratio | Percentage of requests served from cache | 85-95% optimal |
| TTL | Time To Live for cached content | 24 hours, 7 days |
| Invalidation | Force cache refresh | Clear cache after deployment |
| WAF | Web Application Firewall | DDoS protection, rate limiting |

## CloudFront Management

### Basic Distribution Configuration
```json
{
  "DistributionConfig": {
    "CallerReference": "my-distribution-2024",
    "Comment": "Production CDN distribution",
    "DefaultCacheBehavior": {
      "TargetOriginId": "my-origin",
      "ViewerProtocolPolicy": "redirect-to-https",
      "CachePolicyId": "4135ea2d-6df8-44a3-9df3-4b5a84be39ad",
      "Compress": true,
      "TrustedSigners": {
        "Enabled": false,
        "Quantity": 0
      }
    },
    "Origins": {
      "Quantity": 1,
      "Items": [
        {
          "Id": "my-origin",
          "DomainName": "example.com",
          "CustomOriginConfig": {
            "HTTPPort": 80,
            "HTTPSPort": 443,
            "OriginProtocolPolicy": "https-only",
            "OriginSslProtocols": {
              "Quantity": 3,
              "Items": ["TLSv1", "TLSv1.1", "TLSv1.2"]
            }
          }
        }
      ]
    },
    "Enabled": true,
    "PriceClass": "PriceClass_All"
  }
}
```

### Custom Cache Behaviors
```json
{
  "CacheBehaviors": {
    "Quantity": 3,
    "Items": [
      {
        "PathPattern": "/api/*",
        "TargetOriginId": "api-origin",
        "ViewerProtocolPolicy": "https-only",
        "CachePolicyId": "4135ea2d-6df8-44a3-9df3-4b5a84be39ad",
        "OriginRequestPolicyId": "88a5eaf4-2fd4-4709-b370-b4c650ea3fcf",
        "ResponseHeadersPolicyId": "60669652-455b-4ae9-85a4-c4c02393f86c",
        "TTL": 0,
        "Compress": true
      },
      {
        "PathPattern": "/static/*",
        "TargetOriginId": "static-origin",
        "ViewerProtocolPolicy": "redirect-to-https",
        "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6",
        "TTL": 31536000,
        "Compress": true
      },
      {
        "PathPattern": "/images/*",
        "TargetOriginId": "images-origin",
        "ViewerProtocolPolicy": "redirect-to-https",
        "CachePolicyId": "4135ea2d-6df8-44a3-9df3-4b5a84be39ad",
        "TTL": 86400,
        "Compress": true
      }
    ]
  }
}
```

### Lambda@Edge Functions
```javascript
// Viewer Request Function
exports.handler = (event, context, callback) => {
    const request = event.Records[0].cf.request;
    const headers = request.headers;
    
    // Add security headers
    headers['strict-transport-security'] = [{
        key: 'Strict-Transport-Security',
        value: 'max-age=31536000; includeSubDomains; preload'
    }];
    
    // Mobile redirect
    const userAgent = headers['user-agent'][0].value.toLowerCase();
    if (userAgent.includes('mobile') && !request.uri.startsWith('/mobile/')) {
        const response = {
            status: '302',
            statusDescription: 'Found',
            headers: {
                location: [{
                    key: 'Location',
                    value: '/mobile' + request.uri
                }]
            }
        };
        callback(null, response);
        return;
    }
    
    // A/B Testing
    if (request.uri === '/') {
        const random = Math.random();
        if (random < 0.5) {
            request.uri = '/index-a.html';
        } else {
            request.uri = '/index-b.html';
        }
        
        headers['x-experiment-variant'] = [{
            key: 'X-Experiment-Variant',
            value: random < 0.5 ? 'A' : 'B'
        }];
    }
    
    callback(null, request);
};

// Origin Response Function
exports.handler = (event, context, callback) => {
    const response = event.Records[0].cf.response;
    const headers = response.headers;
    
    // Add security headers
    headers['x-content-type-options'] = [{
        key: 'X-Content-Type-Options',
        value: 'nosniff'
    }];
    
    headers['x-frame-options'] = [{
        key: 'X-Frame-Options',
        value: 'DENY'
    }];
    
    headers['referrer-policy'] = [{
        key: 'Referrer-Policy',
        value: 'strict-origin-when-cross-origin'
    }];
    
    // Custom caching headers
    if (response.status === '200') {
        const uri = event.Records[0].cf.request.uri;
        
        if (uri.match(/\.(js|css|png|jpg|jpeg|gif|svg)$/)) {
            headers['cache-control'] = [{
                key: 'Cache-Control',
                value: 'public, max-age=31536000, immutable'
            }];
        } else if (uri.match(/\.(html|htm)$/)) {
            headers['cache-control'] = [{
                key: 'Cache-Control',
                value: 'public, max-age=300, must-revalidate'
            }];
        }
    }
    
    callback(null, response);
};
```

### AWS CLI Commands
```bash
# Create distribution
aws cloudfront create-distribution --distribution-config file://distribution-config.json

# Get distribution info
aws cloudfront get-distribution --id E1234567890123

# Update distribution
aws cloudfront update-distribution --id E1234567890123 --distribution-config file://updated-config.json --if-match ETAG_VALUE

# Create invalidation
aws cloudfront create-invalidation --distribution-id E1234567890123 --paths "/*" "/api/*" "/static/css/*"

# List distributions
aws cloudfront list-distributions --query 'DistributionList.Items[*].[Id,DomainName,Status,Comment]' --output table

# Get invalidation status
aws cloudfront get-invalidation --distribution-id E1234567890123 --id INVALIDATION_ID

# Wait for distribution deployment
aws cloudfront wait distribution-deployed --id E1234567890123
```

## CloudFlare Configuration

### Page Rules Configuration
```javascript
// Cloudflare API - Create Page Rule
const createPageRule = async (zoneId, rule) => {
  const response = await fetch(`https://api.cloudflare.com/client/v4/zones/${zoneId}/pagerules`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${process.env.CLOUDFLARE_API_TOKEN}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      targets: rule.targets,
      actions: rule.actions,
      priority: rule.priority,
      status: 'active'
    })
  });
  
  return await response.json();
};

// Static asset caching
const staticCacheRule = {
  targets: [
    {
      target: 'url',
      constraint: {
        operator: 'matches',
        value: 'example.com/static/*'
      }
    }
  ],
  actions: [
    {
      id: 'cache_level',
      value: 'cache_everything'
    },
    {
      id: 'edge_cache_ttl',
      value: 31536000 // 1 year
    }
  ],
  priority: 1
};

// API bypass cache
const apiBypassRule = {
  targets: [
    {
      target: 'url',
      constraint: {
        operator: 'matches',
        value: 'example.com/api/*'
      }
    }
  ],
  actions: [
    {
      id: 'cache_level',
      value: 'bypass'
    }
  ],
  priority: 2
};
```

### Cache Rules with Cloudflare API
```javascript
// Advanced cache configuration
const configureCacheRules = async (zoneId) => {
  const rules = [
    {
      expression: '(http.request.uri.path matches "^/static/.*\\.(css|js|png|jpg|jpeg|gif|svg|woff|woff2)$")',
      action: 'set_cache_settings',
      action_parameters: {
        cache: true,
        edge_ttl: {
          mode: 'override_origin',
          default: 31536000
        },
        browser_ttl: {
          mode: 'override_origin',
          default: 31536000
        }
      },
      description: 'Cache static assets for 1 year'
    },
    {
      expression: '(http.request.uri.path matches "^/api/")',
      action: 'set_cache_settings',
      action_parameters: {
        cache: false
      },
      description: 'Bypass cache for API endpoints'
    },
    {
      expression: '(http.request.uri.path eq "/")',
      action: 'set_cache_settings',
      action_parameters: {
        cache: true,
        edge_ttl: {
          mode: 'override_origin',
          default: 300
        }
      },
      description: 'Cache homepage for 5 minutes'
    }
  ];
  
  for (const rule of rules) {
    await createCacheRule(zoneId, rule);
  }
};

const createCacheRule = async (zoneId, rule) => {
  const response = await fetch(`https://api.cloudflare.com/client/v4/zones/${zoneId}/rulesets`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${process.env.CLOUDFLARE_API_TOKEN}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      name: 'Custom Cache Rules',
      kind: 'zone',
      phase: 'http_request_cache_settings',
      rules: [rule]
    })
  });
  
  return await response.json();
};
```

### Workers for Advanced Logic
```javascript
// Cloudflare Worker for A/B Testing
addEventListener('fetch', event => {
  event.respondWith(handleRequest(event.request));
});

async function handleRequest(request) {
  const url = new URL(request.url);
  
  // Skip A/B testing for admin and API routes
  if (url.pathname.startsWith('/admin') || url.pathname.startsWith('/api')) {
    return fetch(request);
  }
  
  // Determine test variant
  const variant = getTestVariant(request);
  
  // Modify request for variant B
  if (variant === 'B' && url.pathname === '/') {
    url.pathname = '/variant-b';
    const modifiedRequest = new Request(url, request);
    const response = await fetch(modifiedRequest);
    
    // Add variant header
    const modifiedResponse = new Response(response.body, response);
    modifiedResponse.headers.set('X-AB-Variant', 'B');
    return modifiedResponse;
  }
  
  const response = await fetch(request);
  const modifiedResponse = new Response(response.body, response);
  modifiedResponse.headers.set('X-AB-Variant', 'A');
  
  return modifiedResponse;
}

function getTestVariant(request) {
  // Check for existing variant cookie
  const cookies = request.headers.get('Cookie') || '';
  const variantMatch = cookies.match(/ab_variant=([AB])/);
  
  if (variantMatch) {
    return variantMatch[1];
  }
  
  // Assign variant based on IP hash
  const ip = request.headers.get('CF-Connecting-IP') || '';
  const hash = Array.from(ip).reduce((a, b) => a + b.charCodeAt(0), 0);
  
  return hash % 2 === 0 ? 'A' : 'B';
}
```

## Edge Caching Strategies

### Cache Control Headers
```javascript
// Express.js middleware for cache headers
const setCacheHeaders = (req, res, next) => {
  const path = req.path;
  
  if (path.match(/\.(js|css|png|jpg|jpeg|gif|svg|woff|woff2)$/)) {
    // Static assets - cache for 1 year
    res.set({
      'Cache-Control': 'public, max-age=31536000, immutable',
      'Expires': new Date(Date.now() + 31536000000).toUTCString()
    });
  } else if (path.match(/\.(html|htm)$/)) {
    // HTML files - cache for 5 minutes with revalidation
    res.set({
      'Cache-Control': 'public, max-age=300, must-revalidate',
      'ETag': generateETag(req.path)
    });
  } else if (path.startsWith('/api/')) {
    // API endpoints - no cache by default
    res.set({
      'Cache-Control': 'no-cache, no-store, must-revalidate',
      'Pragma': 'no-cache',
      'Expires': '0'
    });
  } else {
    // Default - cache for 1 hour
    res.set({
      'Cache-Control': 'public, max-age=3600'
    });
  }
  
  next();
};

const generateETag = (path) => {
  const crypto = require('crypto');
  const hash = crypto.createHash('md5');
  hash.update(path + Date.now());
  return `"${hash.digest('hex')}"`;
};
```

### Intelligent Caching Logic
```javascript
// Advanced caching strategy
class CacheManager {
  constructor() {
    this.cacheRules = new Map([
      // Static assets
      [/\.(js|css|png|jpg|jpeg|gif|svg|woff|woff2|ico)$/, {
        ttl: 31536000, // 1 year
        public: true,
        immutable: true
      }],
      
      // API responses
      [/^\/api\/data/, {
        ttl: 300, // 5 minutes
        public: true,
        staleWhileRevalidate: 600
      }],
      
      // User-specific API
      [/^\/api\/user/, {
        ttl: 0, // No cache
        private: true
      }],
      
      // HTML pages
      [/\.(html|htm)$/, {
        ttl: 300, // 5 minutes
        public: true,
        mustRevalidate: true
      }]
    ]);
  }
  
  getCacheHeaders(path, userContext = {}) {
    for (const [pattern, config] of this.cacheRules) {
      if (pattern.test(path)) {
        return this.buildCacheHeaders(config, userContext);
      }
    }
    
    // Default cache behavior
    return this.buildCacheHeaders({ ttl: 3600, public: true });
  }
  
  buildCacheHeaders(config, userContext) {
    const headers = {};
    
    if (config.ttl === 0) {
      headers['Cache-Control'] = 'no-cache, no-store, must-revalidate';
      headers['Pragma'] = 'no-cache';
      headers['Expires'] = '0';
      return headers;
    }
    
    let cacheControl = [];
    
    if (config.public && !config.private) {
      cacheControl.push('public');
    } else {
      cacheControl.push('private');
    }
    
    cacheControl.push(`max-age=${config.ttl}`);
    
    if (config.staleWhileRevalidate) {
      cacheControl.push(`stale-while-revalidate=${config.staleWhileRevalidate}`);
    }
    
    if (config.mustRevalidate) {
      cacheControl.push('must-revalidate');
    }
    
    if (config.immutable) {
      cacheControl.push('immutable');
    }
    
    headers['Cache-Control'] = cacheControl.join(', ');
    
    if (config.ttl > 0) {
      headers['Expires'] = new Date(Date.now() + config.ttl * 1000).toUTCString();
    }
    
    return headers;
  }
}

// Usage
const cacheManager = new CacheManager();

app.use((req, res, next) => {
  const headers = cacheManager.getCacheHeaders(req.path, { userId: req.user?.id });
  
  Object.entries(headers).forEach(([key, value]) => {
    res.set(key, value);
  });
  
  next();
});
```

### Cache Invalidation Strategies
```javascript
// Intelligent cache invalidation
class CacheInvalidator {
  constructor() {
    this.invalidationPatterns = new Map([
      ['content-update', ['/api/content/*', '/*.html', '/sitemap.xml']],
      ['user-update', ['/api/user/*', '/profile/*']],
      ['product-update', ['/api/products/*', '/products/*', '/search/*']],
      ['deployment', ['/*']]
    ]);
  }
  
  async invalidate(event, metadata = {}) {
    const patterns = this.invalidationPatterns.get(event);
    
    if (!patterns) {
      console.warn(`Unknown invalidation event: ${event}`);
      return;
    }
    
    // CloudFront invalidation
    if (process.env.CLOUDFRONT_DISTRIBUTION_ID) {
      await this.invalidateCloudFront(patterns, metadata);
    }
    
    // CloudFlare cache purge
    if (process.env.CLOUDFLARE_ZONE_ID) {
      await this.purgeCloudFlare(patterns, metadata);
    }
    
    // Custom CDN invalidation
    await this.invalidateCustomCDN(patterns, metadata);
  }
  
  async invalidateCloudFront(patterns, metadata) {
    const AWS = require('aws-sdk');
    const cloudfront = new AWS.CloudFront();
    
    try {
      const params = {
        DistributionId: process.env.CLOUDFRONT_DISTRIBUTION_ID,
        InvalidationBatch: {
          Paths: {
            Quantity: patterns.length,
            Items: patterns
          },
          CallerReference: `${Date.now()}-${metadata.source || 'api'}`
        }
      };
      
      const result = await cloudfront.createInvalidation(params).promise();
      
      console.log('CloudFront invalidation created:', result.Invalidation.Id);
      
      return result.Invalidation.Id;
    } catch (error) {
      console.error('CloudFront invalidation failed:', error);
      throw error;
    }
  }
  
  async purgeCloudFlare(patterns, metadata) {
    const zoneId = process.env.CLOUDFLARE_ZONE_ID;
    const apiToken = process.env.CLOUDFLARE_API_TOKEN;
    
    // Convert patterns to full URLs for CloudFlare
    const urls = patterns.map(pattern => {
      const baseUrl = process.env.SITE_URL || 'https://example.com';
      return baseUrl + pattern.replace('/*', '');
    });
    
    try {
      const response = await fetch(`https://api.cloudflare.com/client/v4/zones/${zoneId}/purge_cache`, {
        method: 'POST',
        headers: {
          'Authorization': `Bearer ${apiToken}`,
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          files: urls
        })
      });
      
      const result = await response.json();
      
      if (result.success) {
        console.log('CloudFlare cache purged successfully');
      } else {
        console.error('CloudFlare purge failed:', result.errors);
      }
      
      return result;
    } catch (error) {
      console.error('CloudFlare purge failed:', error);
      throw error;
    }
  }
  
  async invalidateCustomCDN(patterns, metadata) {
    // Implement custom CDN invalidation logic
    console.log('Custom CDN invalidation:', patterns);
  }
}

// Usage in API endpoints
const cacheInvalidator = new CacheInvalidator();

app.post('/api/content', async (req, res) => {
  try {
    const content = await createContent(req.body);
    
    // Invalidate related caches
    await cacheInvalidator.invalidate('content-update', {
      source: 'content-api',
      contentId: content.id
    });
    
    res.status(201).json(content);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

## Performance Optimization

### Image Optimization
```javascript
// Image optimization with CDN
class ImageOptimizer {
  constructor() {
    this.cdnBaseUrl = process.env.CDN_BASE_URL;
    this.imageFormats = ['webp', 'avif', 'jpg', 'png'];
    this.qualitySettings = {
      high: 90,
      medium: 75,
      low: 60
    };
  }
  
  generateOptimizedUrl(imagePath, options = {}) {
    const {
      width,
      height,
      quality = 'medium',
      format = 'auto',
      crop = 'smart'
    } = options;
    
    const params = new URLSearchParams();
    
    if (width) params.set('w', width);
    if (height) params.set('h', height);
    
    params.set('q', this.qualitySettings[quality] || this.qualitySettings.medium);
    params.set('f', format);
    
    if (crop && (width || height)) {
      params.set('crop', crop);
    }
    
    return `${this.cdnBaseUrl}${imagePath}?${params.toString()}`;
  }
  
  generateResponsiveUrls(imagePath, breakpoints = [320, 640, 1024, 1280]) {
    return breakpoints.map(width => ({
      width,
      url: this.generateOptimizedUrl(imagePath, {
        width,
        quality: width <= 640 ? 'medium' : 'high',
        format: 'webp'
      })
    }));
  }
  
  generateSrcSet(imagePath, breakpoints) {
    const urls = this.generateResponsiveUrls(imagePath, breakpoints);
    return urls.map(({ url, width }) => `${url} ${width}w`).join(', ');
  }
}

// Usage in templates
const imageOptimizer = new ImageOptimizer();

const generateImageTags = (imagePath, alt, sizes = '100vw') => {
  const srcSet = imageOptimizer.generateSrcSet(imagePath, [320, 640, 1024, 1280]);
  const fallbackUrl = imageOptimizer.generateOptimizedUrl(imagePath, {
    width: 1024,
    quality: 'high'
  });
  
  return `
    <img
      src="${fallbackUrl}"
      srcset="${srcSet}"
      sizes="${sizes}"
      alt="${alt}"
      loading="lazy"
      decoding="async"
    />
  `;
};
```

### Compression and Minification
```javascript
// Asset compression middleware
const compression = require('compression');
const minify = require('html-minifier-terser');

// Intelligent compression
const compressionMiddleware = compression({
  level: 6,
  threshold: 1024, // Only compress responses > 1KB
  filter: (req, res) => {
    // Don't compress if client doesn't support it
    if (req.headers['x-no-compression']) {
      return false;
    }
    
    // Compress JSON, HTML, CSS, JavaScript
    const contentType = res.get('Content-Type');
    return /json|html|css|javascript/.test(contentType);
  }
});

// HTML minification
const htmlMinificationMiddleware = (req, res, next) => {
  if (req.path.match(/\.(html|htm)$/)) {
    const originalSend = res.send;
    
    res.send = function(html) {
      if (typeof html === 'string') {
        const minified = minify.minify(html, {
          collapseWhitespace: true,
          removeComments: true,
          removeRedundantAttributes: true,
          removeScriptTypeAttributes: true,
          removeStyleLinkTypeAttributes: true,
          useShortDoctype: true,
          minifyCSS: true,
          minifyJS: true
        });
        
        return originalSend.call(this, minified);
      }
      
      return originalSend.call(this, html);
    };
  }
  
  next();
};

app.use(compressionMiddleware);
app.use(htmlMinificationMiddleware);
```

### Preloading and Resource Hints
```javascript
// Resource hints generator
class ResourceHintsGenerator {
  constructor() {
    this.criticalResources = new Set();
    this.preconnectDomains = new Set();
    this.dnsPrefetchDomains = new Set();
  }
  
  addCriticalResource(url, type = 'script') {
    this.criticalResources.add({ url, type });
  }
  
  addPreconnectDomain(domain) {
    this.preconnectDomains.add(domain);
  }
  
  addDnsPrefetchDomain(domain) {
    this.dnsPrefetchDomains.add(domain);
  }
  
  generateHints() {
    let hints = '';
    
    // DNS prefetch
    for (const domain of this.dnsPrefetchDomains) {
      hints += `<link rel="dns-prefetch" href="//${domain}">\n`;
    }
    
    // Preconnect
    for (const domain of this.preconnectDomains) {
      hints += `<link rel="preconnect" href="//${domain}" crossorigin>\n`;
    }
    
    // Preload critical resources
    for (const resource of this.criticalResources) {
      hints += `<link rel="preload" href="${resource.url}" as="${resource.type}">\n`;
    }
    
    return hints;
  }
}

// Initialize with common resources
const resourceHints = new ResourceHintsGenerator();

// Add common external domains
resourceHints.addDnsPrefetchDomain('fonts.googleapis.com');
resourceHints.addDnsPrefetchDomain('fonts.gstatic.com');
resourceHints.addPreconnectDomain('cdn.example.com');

// Add critical resources
resourceHints.addCriticalResource('/css/critical.css', 'style');
resourceHints.addCriticalResource('/js/app.js', 'script');

// Middleware to inject resource hints
app.use((req, res, next) => {
  if (req.path === '/' || req.path.match(/\.html$/)) {
    const originalSend = res.send;
    
    res.send = function(html) {
      if (typeof html === 'string') {
        const hints = resourceHints.generateHints();
        const modifiedHtml = html.replace('<head>', `<head>\n${hints}`);
        return originalSend.call(this, modifiedHtml);
      }
      
      return originalSend.call(this, html);
    };
  }
  
  next();
});
```

## Security Configuration

### WAF Rules Configuration
```javascript
// CloudFront WAF configuration
const createWAFRules = async () => {
  const wafRules = [
    {
      name: 'RateLimitRule',
      statement: {
        rateBasedStatement: {
          limit: 2000,
          aggregateKeyType: 'IP'
        }
      },
      action: { block: {} },
      priority: 1
    },
    {
      name: 'SQLInjectionRule',
      statement: {
        sqliMatchStatement: {
          fieldToMatch: {
            allQueryArguments: {}
          },
          textTransformations: [
            {
              priority: 1,
              type: 'URL_DECODE'
            },
            {
              priority: 2,
              type: 'HTML_ENTITY_DECODE'
            }
          ]
        }
      },
      action: { block: {} },
      priority: 2
    },
    {
      name: 'XSSRule',
      statement: {
        xssMatchStatement: {
          fieldToMatch: {
            allQueryArguments: {}
          },
          textTransformations: [
            {
              priority: 1,
              type: 'URL_DECODE'
            },
            {
              priority: 2,
              type: 'HTML_ENTITY_DECODE'
            }
          ]
        }
      },
      action: { block: {} },
      priority: 3
    }
  ];
  
  return wafRules;
};
```

### Security Headers
```javascript
// Comprehensive security headers
const securityHeadersMiddleware = (req, res, next) => {
  // Content Security Policy
  res.set('Content-Security-Policy', [
    "default-src 'self'",
    "script-src 'self' 'unsafe-inline' 'unsafe-eval' https://cdn.example.com",
    "style-src 'self' 'unsafe-inline' https://fonts.googleapis.com",
    "font-src 'self' https://fonts.gstatic.com",
    "img-src 'self' data: https: blob:",
    "connect-src 'self' https://api.example.com",
    "frame-ancestors 'none'",
    "base-uri 'self'",
    "form-action 'self'"
  ].join('; '));
  
  // Other security headers
  res.set({
    'Strict-Transport-Security': 'max-age=31536000; includeSubDomains; preload',
    'X-Content-Type-Options': 'nosniff',
    'X-Frame-Options': 'DENY',
    'X-XSS-Protection': '1; mode=block',
    'Referrer-Policy': 'strict-origin-when-cross-origin',
    'Permissions-Policy': 'camera=(), microphone=(), geolocation=()',
    'Cross-Origin-Embedder-Policy': 'require-corp',
    'Cross-Origin-Opener-Policy': 'same-origin',
    'Cross-Origin-Resource-Policy': 'cross-origin'
  });
  
  next();
};

app.use(securityHeadersMiddleware);
```

## Monitoring & Analytics

### CDN Analytics Dashboard
```javascript
// CDN analytics collector
class CDNAnalytics {
  constructor() {
    this.metrics = {
      requests: 0,
      cacheHits: 0,
      cacheMisses: 0,
      bandwidth: 0,
      errors: 0
    };
  }
  
  async collectCloudFrontMetrics(distributionId, startTime, endTime) {
    const AWS = require('aws-sdk');
    const cloudwatch = new AWS.CloudWatch();
    
    const metrics = [
      'Requests',
      'CacheHitRate',
      'OriginLatency',
      'BytesDownloaded',
      '4xxErrorRate',
      '5xxErrorRate'
    ];
    
    const results = {};
    
    for (const metric of metrics) {
      const params = {
        Namespace: 'AWS/CloudFront',
        MetricName: metric,
        Dimensions: [
          {
            Name: 'DistributionId',
            Value: distributionId
          }
        ],
        StartTime: startTime,
        EndTime: endTime,
        Period: 300, // 5 minutes
        Statistics: ['Average', 'Sum']
      };
      
      const data = await cloudwatch.getMetricStatistics(params).promise();
      results[metric] = data.Datapoints;
    }
    
    return results;
  }
  
  async collectCloudFlareMetrics(zoneId, startTime, endTime) {
    const response = await fetch(`https://api.cloudflare.com/client/v4/zones/${zoneId}/analytics/dashboard`, {
      method: 'GET',
      headers: {
        'Authorization': `Bearer ${process.env.CLOUDFLARE_API_TOKEN}`
      },
      body: new URLSearchParams({
        since: startTime.toISOString(),
        until: endTime.toISOString(),
        continuous: true
      })
    });
    
    return await response.json();
  }
  
  generateReport(metrics) {
    const cacheHitRatio = (metrics.cacheHits / (metrics.cacheHits + metrics.cacheMisses)) * 100;
    const errorRate = (metrics.errors / metrics.requests) * 100;
    
    return {
      summary: {
        totalRequests: metrics.requests,
        cacheHitRatio: cacheHitRatio.toFixed(2) + '%',
        errorRate: errorRate.toFixed(2) + '%',
        bandwidth: this.formatBytes(metrics.bandwidth)
      },
      recommendations: this.generateRecommendations(metrics)
    };
  }
  
  generateRecommendations(metrics) {
    const recommendations = [];
    
    const cacheHitRatio = (metrics.cacheHits / (metrics.cacheHits + metrics.cacheMisses)) * 100;
    
    if (cacheHitRatio < 85) {
      recommendations.push({
        type: 'cache_optimization',
        message: 'Consider increasing cache TTL for static assets',
        priority: 'high'
      });
    }
    
    if (metrics.errors / metrics.requests > 0.01) {
      recommendations.push({
        type: 'error_investigation',
        message: 'High error rate detected, investigate origin server',
        priority: 'critical'
      });
    }
    
    return recommendations;
  }
  
  formatBytes(bytes) {
    const sizes = ['Bytes', 'KB', 'MB', 'GB', 'TB'];
    if (bytes === 0) return '0 Byte';
    const i = parseInt(Math.floor(Math.log(bytes) / Math.log(1024)));
    return Math.round(bytes / Math.pow(1024, i) * 100) / 100 + ' ' + sizes[i];
  }
}
```

## Cost Optimization

### CDN Cost Analysis
```javascript
// CDN cost optimization analyzer
class CDNCostOptimizer {
  constructor() {
    this.pricingTiers = {
      cloudfront: {
        regions: {
          'us-east-1': { requests: 0.0075, dataTransfer: 0.085 },
          'eu-west-1': { requests: 0.0075, dataTransfer: 0.085 },
          'ap-southeast-1': { requests: 0.0100, dataTransfer: 0.140 }
        }
      },
      cloudflare: {
        free: { requests: 'unlimited', dataTransfer: 'unlimited', features: 'basic' },
        pro: { requests: 'unlimited', dataTransfer: 'unlimited', features: 'advanced' },
        business: { requests: 'unlimited', dataTransfer: 'unlimited', features: 'enterprise' }
      }
    };
  }
  
  analyzeUsagePatterns(metrics) {
    const analysis = {
      requestDistribution: this.analyzeRequestDistribution(metrics),
      bandwidthPatterns: this.analyzeBandwidthPatterns(metrics),
      cacheEfficiency: this.analyzeCacheEfficiency(metrics),
      recommendations: []
    };
    
    // Generate cost optimization recommendations
    analysis.recommendations = this.generateCostRecommendations(analysis);
    
    return analysis;
  }
  
  analyzeRequestDistribution(metrics) {
    const distribution = {};
    
    // Analyze by geographic region
    for (const [region, data] of Object.entries(metrics.byRegion || {})) {
      distribution[region] = {
        requests: data.requests,
        percentage: (data.requests / metrics.totalRequests) * 100,
        avgLatency: data.avgLatency
      };
    }
    
    return distribution;
  }
  
  analyzeBandwidthPatterns(metrics) {
    const patterns = {
      peakHours: [],
      contentTypes: {},
      averageBandwidth: metrics.totalBandwidth / metrics.totalRequests
    };
    
    // Identify peak usage hours
    if (metrics.hourlyData) {
      const sortedHours = Object.entries(metrics.hourlyData)
        .sort(([,a], [,b]) => b.bandwidth - a.bandwidth)
        .slice(0, 5);
      
      patterns.peakHours = sortedHours.map(([hour, data]) => ({
        hour: parseInt(hour),
        bandwidth: data.bandwidth,
        requests: data.requests
      }));
    }
    
    return patterns;
  }
  
  analyzeCacheEfficiency(metrics) {
    const cacheHitRatio = (metrics.cacheHits / (metrics.cacheHits + metrics.cacheMisses)) * 100;
    const originBandwidthSaved = metrics.cacheHits * metrics.averageResponseSize;
    
    return {
      hitRatio: cacheHitRatio,
      bandwidthSaved: originBandwidthSaved,
      costSaved: this.calculateCacheSavings(originBandwidthSaved),
      efficiency: cacheHitRatio > 90 ? 'excellent' : cacheHitRatio > 80 ? 'good' : 'needs_improvement'
    };
  }
  
  generateCostRecommendations(analysis) {
    const recommendations = [];
    
    // Cache efficiency recommendations
    if (analysis.cacheEfficiency.hitRatio < 80) {
      recommendations.push({
        type: 'cache_optimization',
        priority: 'high',
        title: 'Improve Cache Hit Ratio',
        description: 'Current cache hit ratio is below optimal. Consider increasing TTL for static assets.',
        potentialSavings: 'Up to 30% reduction in origin bandwidth costs'
      });
    }
    
    // Geographic optimization
    const topRegions = Object.entries(analysis.requestDistribution)
      .sort(([,a], [,b]) => b.percentage - a.percentage)
      .slice(0, 3);
    
    if (topRegions.some(([, data]) => data.avgLatency > 200)) {
      recommendations.push({
        type: 'geographic_optimization',
        priority: 'medium',
        title: 'Add Edge Locations',
        description: 'High latency detected in major regions. Consider adding more edge locations.',
        potentialSavings: '10-15% improvement in user experience'
      });
    }
    
    return recommendations;
  }
  
  calculateCacheSavings(bandwidthSaved) {
    // Estimate cost savings based on reduced origin bandwidth
    const costPerGB = 0.085; // Example CloudFront pricing
    const savingsUSD = (bandwidthSaved / 1024 / 1024 / 1024) * costPerGB;
    
    return {
      amount: savingsUSD,
      currency: 'USD',
      period: 'monthly'
    };
  }
}
```

## Production Patterns

### Blue-Green CDN Deployment
```javascript
// Blue-green deployment with CDN
class CDNDeploymentManager {
  constructor() {
    this.distributions = {
      blue: process.env.CLOUDFRONT_BLUE_DISTRIBUTION,
      green: process.env.CLOUDFRONT_GREEN_DISTRIBUTION
    };
    this.activeDistribution = 'blue';
  }
  
  async deployToInactive() {
    const inactiveColor = this.activeDistribution === 'blue' ? 'green' : 'blue';
    const distributionId = this.distributions[inactiveColor];
    
    console.log(`Deploying to ${inactiveColor} distribution: ${distributionId}`);
    
    // Update origin configuration
    await this.updateDistributionOrigin(distributionId, process.env.NEW_ORIGIN_DOMAIN);
    
    // Wait for deployment to complete
    await this.waitForDistributionDeployment(distributionId);
    
    // Verify deployment
    const isHealthy = await this.verifyDistributionHealth(distributionId);
    
    if (!isHealthy) {
      throw new Error(`${inactiveColor} distribution health check failed`);
    }
    
    return { distributionId, color: inactiveColor };
  }
  
  async switchTraffic(targetDistribution) {
    const targetColor = this.getDistributionColor(targetDistribution);
    
    console.log(`Switching traffic to ${targetColor} distribution`);
    
    // Update DNS records to point to new distribution
    await this.updateDNSRecord(targetDistribution);
    
    // Update load balancer configuration if applicable
    await this.updateLoadBalancer(targetDistribution);
    
    this.activeDistribution = targetColor;
    
    console.log(`Traffic successfully switched to ${targetColor}`);
  }
  
  async rollback() {
    const previousColor = this.activeDistribution === 'blue' ? 'green' : 'blue';
    const previousDistribution = this.distributions[previousColor];
    
    console.log(`Rolling back to ${previousColor} distribution`);
    
    await this.switchTraffic(previousDistribution);
  }
  
  async updateDistributionOrigin(distributionId, newOriginDomain) {
    const AWS = require('aws-sdk');
    const cloudfront = new AWS.CloudFront();
    
    // Get current distribution config
    const { Distribution, ETag } = await cloudfront.getDistribution({
      Id: distributionId
    }).promise();
    
    // Update origin domain
    Distribution.DistributionConfig.Origins.Items[0].DomainName = newOriginDomain;
    
    // Update distribution
    await cloudfront.updateDistribution({
      Id: distributionId,
      DistributionConfig: Distribution.DistributionConfig,
      IfMatch: ETag
    }).promise();
  }
  
  async waitForDistributionDeployment(distributionId) {
    const AWS = require('aws-sdk');
    const cloudfront = new AWS.CloudFront();
    
    return new Promise((resolve, reject) => {
      const checkStatus = async () => {
        try {
          const { Distribution } = await cloudfront.getDistribution({
            Id: distributionId
          }).promise();
          
          if (Distribution.Status === 'Deployed') {
            resolve();
          } else {
            console.log(`Distribution ${distributionId} status: ${Distribution.Status}`);
            setTimeout(checkStatus, 30000); // Check every 30 seconds
          }
        } catch (error) {
          reject(error);
        }
      };
      
      checkStatus();
    });
  }
  
  async verifyDistributionHealth(distributionId) {
    // Get distribution domain
    const domain = await this.getDistributionDomain(distributionId);
    
    // Perform health checks
    const healthChecks = [
      this.checkEndpoint(`https://${domain}/health`),
      this.checkEndpoint(`https://${domain}/api/status`),
      this.checkCacheHeaders(`https://${domain}/static/test.css`)
    ];
    
    const results = await Promise.allSettled(healthChecks);
    
    return results.every(result => result.status === 'fulfilled');
  }
  
  async checkEndpoint(url) {
    const response = await fetch(url, { timeout: 10000 });
    
    if (!response.ok) {
      throw new Error(`Health check failed for ${url}: ${response.status}`);
    }
    
    return true;
  }
  
  async checkCacheHeaders(url) {
    const response = await fetch(url, { timeout: 10000 });
    
    const cacheControl = response.headers.get('cache-control');
    if (!cacheControl || !cacheControl.includes('max-age')) {
      throw new Error(`Missing or invalid cache headers for ${url}`);
    }
    
    return true;
  }
  
  getDistributionColor(distributionId) {
    return Object.entries(this.distributions)
      .find(([, id]) => id === distributionId)?.[0];
  }
  
  async getDistributionDomain(distributionId) {
    const AWS = require('aws-sdk');
    const cloudfront = new AWS.CloudFront();
    
    const { Distribution } = await cloudfront.getDistribution({
      Id: distributionId
    }).promise();
    
    return Distribution.DomainName;
  }
  
  async updateDNSRecord(distributionId) {
    // Implement DNS update logic (Route53, etc.)
    console.log(`Updating DNS to point to distribution: ${distributionId}`);
  }
  
  async updateLoadBalancer(distributionId) {
    // Implement load balancer update logic
    console.log(`Updating load balancer to use distribution: ${distributionId}`);
  }
}

// Usage
const deploymentManager = new CDNDeploymentManager();

const deploy = async () => {
  try {
    // Deploy to inactive distribution
    const { distributionId, color } = await deploymentManager.deployToInactive();
    
    // Switch traffic
    await deploymentManager.switchTraffic(distributionId);
    
    console.log(`Deployment to ${color} completed successfully`);
  } catch (error) {
    console.error('Deployment failed:', error);
    
    // Rollback on failure
    await deploymentManager.rollback();
  }
};
```

---

## Resources
- [Amazon CloudFront Documentation](https://docs.aws.amazon.com/cloudfront/)
- [CloudFlare Documentation](https://developers.cloudflare.com/)
- [CDN Best Practices](https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/http-caching)
- [Web Performance Optimization](https://web.dev/performance/)

---
*Originally compiled from various sources. Contributions welcome!*