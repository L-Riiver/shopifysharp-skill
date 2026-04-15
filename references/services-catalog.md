# ShopifySharp — Services Catalog

All services share identical constructor signatures: `new XxxService(shopDomain, accessToken)`.

---

## Table of Contents

1. Available Services (Comprehensive List)
2. Common Filter Properties
3. ShopService — Store Information
4. Webhook Topics

---

## 1. Available Services

| Class | Interface | Associated Shopify Resource |
|---|---|---|
| `ProductService` | `IProductService` | Products |
| `ProductVariantService` | `IProductVariantService` | Product Variants |
| `ProductImageService` | `IProductImageService` | Product Images |
| `OrderService` | `IOrderService` | Orders |
| `OrderLineItemService` | `IOrderLineItemService` | Order Line Items |
| `DraftOrderService` | `IDraftOrderService` | Draft Orders |
| `CustomerService` | `ICustomerService` | Customers |
| `CustomerAddressService` | `ICustomerAddressService` | Customer Addresses |
| `CollectionService` | `ICollectionService` | Custom Collections |
| `SmartCollectionService` | `ISmartCollectionService` | Smart Collections |
| `CollectService` | `ICollectService` | Product-Collection Links |
| `InventoryItemService` | `IInventoryItemService` | Inventory Items |
| `InventoryLevelService` | `IInventoryLevelService` | Inventory Levels |
| `LocationService` | `ILocationService` | Locations |
| `FulfillmentService` | `IFulfillmentService` | Fulfillments |
| `FulfillmentOrderService` | `IFulfillmentOrderService` | Fulfillment Orders |
| `ShippingZoneService` | `IShippingZoneService` | Shipping Zones |
| `WebhookService` | `IWebhookService` | Webhooks |
| `MetafieldService` | `IMetafieldService` | Metafields |
| `ScriptTagService` | `IScriptTagService` | Script Tags |
| `ThemeService` | `IThemeService` | Themes |
| `AssetService` | `IAssetService` | Theme Assets |
| `PageService` | `IPageService` | Online Store Pages |
| `BlogService` | `IBlogService` | Blogs |
| `ArticleService` | `IArticleService` | Blog Articles |
| `RedirectService` | `IRedirectService` | URL Redirects |
| `PriceRuleService` | `IPriceRuleService` | Price Rules |
| `DiscountCodeService` | `IDiscountCodeService` | Discount Codes |
| `RecurringChargeService` | `IRecurringChargeService` | Recurring Application Charges |
| `UsageChargeService` | `IUsageChargeService` | Usage Charges |
| `ApplicationCreditService` | `IApplicationCreditService` | Application Credits |
| `ShopService` | `IShopService` | Store Information |
| `EventService` | `IEventService` | Events / Audit Log |
| `TransactionService` | `ITransactionService` | Order Transactions |
| `RefundService` | `IRefundService` | Refunds |
| `RiskService` | `IRiskService` | Order Risks |
| `GiftCardService` | `IGiftCardService` | Gift Cards |
| `CountryService` | `ICountryService` | Countries |
| `ProvinceService` | `IProvinceService` | Provinces / States |
| `CarrierService` | `ICarrierService` | Carrier Services |
| `GraphService` | `IGraphService` | GraphQL Admin API |

---

## 2. Common Filter Properties

Most `XxxListFilter` classes expose the following properties:

```csharp
new ProductListFilter
{
    Limit            = 250,               // Max items per page (maximum allowed is 250)
    Fields           = "id,title,status", // Fields to return (comma-separated)
    PageInfo         = pageInfo,          // Cursor for pagination
    Ids              = "1,2,3",           // Filter by specific IDs
    SinceId          = 1234567890,        // Only records with an ID greater than this
    CreatedAtMin     = DateTime.UtcNow.AddDays(-7),
    CreatedAtMax     = DateTime.UtcNow,
    UpdatedAtMin     = DateTime.UtcNow.AddDays(-1),
    UpdatedAtMax     = DateTime.UtcNow,
    PublishedStatus  = "published"        // "published", "unpublished", "any"
}
```

### OrderListFilter Specific Filters

```csharp
new OrderListFilter
{
    Status            = "open",          // open, closed, cancelled, any
    FinancialStatus   = "paid",          // pending, authorized, paid, refunded, voided, any
    FulfillmentStatus = "unfulfilled"    // fulfilled, unfulfilled, partial, restocked, any
}
```

### CustomerListFilter Specific Filters

```csharp
new CustomerListFilter
{
    Email = "user@example.com"
}

// For advanced search utilize SearchAsync:
new CustomerSearchListFilter
{
    Query = "email:user@example.com",
    Limit = 10
}
```

### ProductListFilter Specific Filters

```csharp
new ProductListFilter
{
    Title           = "My Product",
    Vendor          = "My Brand",
    ProductType     = "Apparel",
    Handle          = "my-product-handle",
    CollectionId    = 123456789
}
```

---

## 3. ShopService — Store Information

```csharp
var shopService = new ShopService(shop, token);
var info = await shopService.GetAsync();

Console.WriteLine($"Name:      {info.Name}");
Console.WriteLine($"Plan:      {info.PlanName}");
Console.WriteLine($"Currency:  {info.Currency}");
Console.WriteLine($"Timezone:  {info.Timezone}");
Console.WriteLine($"Email:     {info.Email}");
Console.WriteLine($"Domain:    {info.Domain}");
Console.WriteLine($"Country:   {info.Country}");
```

---

## 4. Webhook Topics

To be used with `WebhookService.CreateAsync(new Webhook { Topic = "...", Address = "...", Format = "json" })`:

```text
orders/create              orders/updated             orders/cancelled
orders/fulfilled           orders/paid                orders/partially_fulfilled
orders/edited              orders/delete

products/create            products/update            products/delete

customers/create           customers/update           customers/delete
customers/enable           customers/disable

inventory_levels/connect   inventory_levels/update    inventory_levels/disconnect
inventory_items/create     inventory_items/update     inventory_items/delete

fulfillments/create        fulfillments/update

checkouts/create           checkouts/update           checkouts/delete

collections/create         collections/update         collections/delete

refunds/create

app/uninstalled
shop/update
themes/create              themes/update              themes/delete
```

> Complete topic list: https://shopify.dev/docs/api/admin-rest/2026-01/resources/webhook#event-topics
