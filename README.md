# Attack Surface Mapping – OWASP Juice Shop

This diagram shows the discovered attack surface of OWASP Juice Shop during reconnaissance.

```mermaid
flowchart TD
    A["OWASP Juice Shop Attack Surface"]

    A --> B["Frontend Pages"]
    B --> B1["Homepage"]
    B --> B2["Product Listing"]
    B --> B3["Product Search"]
    B --> B4["Product Details"]
    B --> B5["Add to Basket"]

    A --> C["Account Features"]
    C --> C1["Login"]
    C --> C2["Registration"]
    C --> C3["Password Reset"]
    C --> C4["Token / Authentication"]

    A --> D["Basket Features"]
    D --> D1["View Basket"]
    D --> D2["Basket Items"]
    D --> D3["Checkout Related Actions"]

    A --> E["Other Features"]
    E --> E1["Language Selection"]
    E --> E2["Score Board Challenge"]
    E --> E3["Contact / Feedback"]

    A --> F["Backend API Endpoints"]
    F --> F1["/rest/admin/application-configuration"]
    F --> F2["/api/Challenges/?name=Score%20Board"]
    F --> F3["/api/Quantities/"]
    F --> F4["/api/Products"]
    F --> F5["/api/BasketItems"]
    F --> F6["/rest/products/search?q="]
```

```mermaid
mindmap
  root((OWASP Juice Shop))
    Frontend Pages
      Homepage
      Product Listing
      Product Search
      Product Details
      Add to Basket
    Account Features
      Login
      Registration
      Password Reset
      Token Authentication
    Basket Features
      View Basket
      Basket Items
      Checkout Actions
    Other Features
      Language Selection
      Score Board Challenge
      Contact Feedback
    Backend API
      /rest/admin/application-configuration
      /api/Challenges
      /api/Quantities
      /api/Products
      /api/BasketItems
      /rest/products/search?q=
```

```mermaid
flowchart TD
    A["OWASP Juice Shop Attack Surface"]

    subgraph Frontend["Frontend Pages"]
        B1["Homepage"]
        B2["Product Listing"]
        B3["Product Search"]
        B4["Product Details"]
        B5["Add to Basket"]
    end

    subgraph Account["Account Features"]
        C1["Login"]
        C2["Registration"]
        C3["Password Reset"]
        C4["Token / Authentication"]
    end

    subgraph Basket["Basket Features"]
        D1["View Basket"]
        D2["Basket Items"]
        D3["Checkout Actions"]
    end

    subgraph Other["Other Features"]
        E1["Language Selection"]
        E2["Score Board Challenge"]
        E3["Contact / Feedback"]
    end

    subgraph API["Backend API Endpoints"]
        F1["/rest/admin/application-configuration"]
        F2["/api/Challenges"]
        F3["/api/Quantities"]
        F4["/api/Products"]
        F5["/api/BasketItems"]
        F6["/rest/products/search?q="]
    end

    A --> Frontend
    A --> Account
    A --> Basket
    A --> Other
    A --> API
```

## Attack Surface Mapping – OWASP Juice Shop

```text
OWASP Juice Shop
|
├── Homepage
│   └── Product Listing
│
├── Product Features
│   ├── Product Search
│   ├── Product Details
│   └── Add to Basket
│
├── Account
│   ├── Login
│   ├── Registration
│   └── Password / Token related functions
│
├── Basket
│   ├── View Basket
│   └── Basket Items
│
├── Other Features
│   ├── Language Selection
│   ├── Score Board Challenge
│   └── Contact / Feedback
│
└── Backend API
    ├── /rest/admin/application-configuration
    ├── /api/Challenges/?name=Score%20Board
    ├── /api/Quantities/
    ├── /api/Products
    ├── /api/BasketItems
    └── /rest/products/search?q=
```