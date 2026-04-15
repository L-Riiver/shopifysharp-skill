# ShopifySharp — GraphQL with IGraphService

**API Version**: `2026-01`
**Official Reference**: https://shopify.dev/docs/api/admin-graphql

---

## Table of Contents

1. Setup and Registration
2. Basic Queries
3. Mutations
4. GraphQL Pagination (Cursors)
5. Bulk Operations
6. GraphQL Error Handling
7. REST Resources Deprecated in 2026-01

---

## 1. Setup and Registration

`IGraphService` is registered within `AddShopifyServices()` (see SKILL.md §4). For direct instantiation:

```csharp
var graphService = new GraphService("your-store.myshopify.com", "shpat_xxx");
```

`PostAsync` accepts:
- `query` (string): GraphQL query or mutation
- `variables` (object, optional): Anonymous or typed variables
- Returns: JSON `string` — must be deserialized manually

---

## 2. Basic Queries

### Product by GID

```csharp
var query = """
    query GetProduct($id: ID!) {
      product(id: $id) {
        id
        title
        status
        vendor
        productType
        totalInventory
        variants(first: 50) {
          edges {
            node {
              id
              sku
              price
              inventoryQuantity
              selectedOptions { name value }
            }
          }
        }
        images(first: 5) {
          edges { node { url altText } }
        }
      }
    }
    """;

var json = await graphService.PostAsync(query, new
{
    id = "gid://shopify/Product/123456789"
});

using var doc = JsonDocument.Parse(json);
var title = doc.RootElement
    .GetProperty("data")
    .GetProperty("product")
    .GetProperty("title")
    .GetString();
```

### Shop Info

```csharp
var query = """
    {
      shop {
        name
        email
        myshopifyDomain
        plan { displayName }
        currencyCode
        billingAddress { country }
      }
    }
    """;

var json = await graphService.PostAsync(query);
```

### Orders with Filter

```csharp
var query = """
    query GetOrders($query: String!, $first: Int!) {
      orders(first: $first, query: $query) {
        edges {
          node {
            id
            name
            email
            totalPriceSet { shopMoney { amount currencyCode } }
            displayFinancialStatus
            displayFulfillmentStatus
            lineItems(first: 10) {
              edges { node { name quantity sku } }
            }
          }
        }
        pageInfo { hasNextPage endCursor }
      }
    }
    """;

var json = await graphService.PostAsync(query, new
{
    query = "financial_status:paid created_at:>2026-01-01",
    first = 50
});
```

---

## 3. Mutations

### Update Product

```csharp
var mutation = """
    mutation UpdateProduct($input: ProductInput!) {
      productUpdate(input: $input) {
        product {
          id
          title
          status
        }
        userErrors { field message }
      }
    }
    """;

var json = await graphService.PostAsync(mutation, new
{
    input = new
    {
        id     = "gid://shopify/Product/123456789",
        title  = "New Title",
        status = "ACTIVE"
    }
});

// Check for userErrors
using var doc = JsonDocument.Parse(json);
var errors = doc.RootElement
    .GetProperty("data")
    .GetProperty("productUpdate")
    .GetProperty("userErrors");

if (errors.GetArrayLength() > 0)
{
    // handle Shopify's business validation errors
}
```

### Adjust Inventory

```csharp
var mutation = """
    mutation AdjustInventory($input: InventoryAdjustItemInput!, $locationId: ID!) {
      inventorySetOnHandQuantities(input: {
        reason: "correction"
        setQuantities: [{
          inventoryItemId: $input
          locationId: $locationId
          quantity: 50
        }]
      }) {
        inventoryAdjustmentGroup { id }
        userErrors { field message }
      }
    }
    """;
```

---

## 4. GraphQL Pagination (Cursors)

GraphQL utilizes cursors leveraging `pageInfo.endCursor` and `pageInfo.hasNextPage`.

```csharp
public async IAsyncEnumerable<JsonElement> GetAllProductsAsync()
{
    string? cursor = null;
    bool hasNextPage = true;

    while (hasNextPage)
    {
        var query = """
            query GetProducts($first: Int!, $after: String) {
              products(first: $first, after: $after) {
                edges {
                  cursor
                  node {
                    id
                    title
                    status
                    totalInventory
                  }
                }
                pageInfo {
                  hasNextPage
                  endCursor
                }
              }
            }
            """;

        var json = await graphService.PostAsync(query, new
        {
            first = 250,
            after = cursor
        });

        using var doc = JsonDocument.Parse(json);
        var products  = doc.RootElement.GetProperty("data").GetProperty("products");
        var pageInfo  = products.GetProperty("pageInfo");

        hasNextPage = pageInfo.GetProperty("hasNextPage").GetBoolean();
        cursor      = pageInfo.GetProperty("endCursor").GetString();

        foreach (var edge in products.GetProperty("edges").EnumerateArray())
        {
            yield return edge.GetProperty("node").Clone();
        }
    }
}
```

---

## 5. Bulk Operations

For exporting huge volumes of data (>10k records). Shopify processes the operation in the background and generates a downloadable JSONL file.

### Step 1 — Initiate Bulk Operation

```csharp
var mutation = """
    mutation {
      bulkOperationRunQuery(
        query: """
          {
            products {
              edges {
                node {
                  id
                  title
                  vendor
                  variants {
                    edges {
                      node {
                        id
                        sku
                        price
                        inventoryQuantity
                      }
                    }
                  }
                }
              }
            }
          }
        """
      ) {
        bulkOperation {
          id
          status
        }
        userErrors { field message }
      }
    }
    """;

var json        = await graphService.PostAsync(mutation);
using var doc   = JsonDocument.Parse(json);
var bulkOpId    = doc.RootElement
    .GetProperty("data")
    .GetProperty("bulkOperationRunQuery")
    .GetProperty("bulkOperation")
    .GetProperty("id")
    .GetString();
```

### Step 2 — Monitor Status via Polling

```csharp
public async Task<string?> WaitForBulkOperationAsync(string bulkOperationId)
{
    var statusQuery = """
        query CheckBulkOperation($id: ID!) {
          node(id: $id) {
            ... on BulkOperation {
              id
              status
              errorCode
              objectCount
              url   // URL for the JSONL file once status = COMPLETED
            }
          }
        }
        """;

    while (true)
    {
        await Task.Delay(TimeSpan.FromSeconds(5));

        var json  = await graphService.PostAsync(statusQuery, new { id = bulkOperationId });
        using var doc  = JsonDocument.Parse(json);
        var node  = doc.RootElement.GetProperty("data").GetProperty("node");
        var status = node.GetProperty("status").GetString();

        if (status == "COMPLETED")
            return node.GetProperty("url").GetString();

        if (status is "FAILED" or "CANCELED")
            throw new Exception($"Bulk operation {status}: {node.GetProperty("errorCode")}");
    }
}
```

### Step 3 — Download and Process the JSONL Response

```csharp
public async IAsyncEnumerable<JsonDocument> DownloadBulkResultAsync(string url)
{
    using var http = new HttpClient();
    var stream     = await http.GetStreamAsync(url);
    using var reader = new StreamReader(stream);

    string? line;
    while ((line = await reader.ReadLineAsync()) is not null)
    {
        if (!string.IsNullOrWhiteSpace(line))
            yield return JsonDocument.Parse(line);
    }
}
```

---

## 6. GraphQL Error Handling

GraphQL consistently returns HTTP 200 — actual errors are inside the resulting JSON.

```csharp
var json = await graphService.PostAsync(query, variables);
using var doc = JsonDocument.Parse(json);

// Top-level error (Authentication issues, malformed queries, rate limits)
if (doc.RootElement.TryGetProperty("errors", out var topErrors))
{
    foreach (var error in topErrors.EnumerateArray())
    {
        var message = error.GetProperty("message").GetString();
        var code    = error.TryGetProperty("extensions", out var ext)
            ? ext.GetProperty("code").GetString()
            : "UNKNOWN";
        logger.LogError("GraphQL error [{Code}]: {Message}", code, message);
    }
    return;
}

// userErrors in mutations (Business validation defects)
if (doc.RootElement
    .GetProperty("data")
    .TryGetProperty("productUpdate", out var result))
{
    var userErrors = result.GetProperty("userErrors");
    if (userErrors.GetArrayLength() > 0)
    {
        foreach (var err in userErrors.EnumerateArray())
        {
            var field   = err.GetProperty("field").GetString();
            var message = err.GetProperty("message").GetString();
            logger.LogWarning("Validation error on {Field}: {Message}", field, message);
        }
    }
}
```

---

## 7. REST Resources Deprecated/Removed in 2026-01

Shopify has migrated or deprecated the following resources in REST for `2026-01`. Use the specified GraphQL equivalent instead:

| Deprecated REST Resource | GraphQL Equivalent |
|---|---|
| `GET /products.json` for >250 items | `products` query + bulk operations |
| `GET /customers/search.json` | `customers(query: "...")` |
| `POST /inventory_levels/adjust.json` | `inventoryAdjustQuantities` mutation |
| `GET /collects.json` | `collections { products }` |
| `Script Tags API` (REST) | App Blocks / Theme Extensions |
| `Storefront API via REST` | Storefront GraphQL API |
| `Checkout API (REST)` | Cart + Checkout GraphQL API |

> Always check the official Shopify API changelog before updating API versions:
> https://shopify.dev/docs/api/release-notes
