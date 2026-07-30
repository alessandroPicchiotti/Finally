# B2B Commerce - Specifica di progetto

## 1. Visione e obiettivi

**B2B Commerce** e una piattaforma e-commerce B2B-first per aziende che acquistano prodotti da cataloghi, listini e condizioni commerciali personalizzate. L'applicazione supporta organizzazioni con piu utenti, ruoli e limiti di spesa, inventario multi-magazzino, ordini, pagamenti, spedizioni, documenti fiscali e resi.

La soluzione utilizza:

- **.NET 10** per tutti i progetti applicativi.
- **Blazor WebAssembly** per il frontend responsive.
- **ASP.NET Core Web API** con controller per backend e integrazioni.
- **Entity Framework Core** come ORM.
- **Microsoft SQL Server** come database transazionale.
- **Server-Sent Events (SSE)** per aggiornamenti server-to-client.
- **Semantic Kernel / HttpClient** con OpenRouter o Cerebras per l'assistente prodotti.
- **Docker Compose** per ambiente locale e distribuzione riproducibile.

### Obiettivi di prodotto

- Consentire a un'azienda di gestire piu acquirenti sotto la stessa organizzazione.
- Mostrare prezzi, sconti, IVA e disponibilita coerenti con il cliente autenticato.
- Ridurre gli errori di ordine tramite varianti, quantita minime, multipli di acquisto e approvazioni.
- Rendere inventario, checkout, pagamento e creazione ordine consistenti e idempotenti.
- Offrire agli operatori strumenti per catalogo, prezzi, ordini, magazzini, resi e documenti.
- Consentire la ricerca conversazionale di prodotti per tipologia, caratteristiche e compatibilita.
- Personalizzare l'esperienza con prodotti visualizzati di recente e ultimi prodotti acquistati.
- Separare le integrazioni esterne dal dominio tramite interfacce sostituibili.

### Utenti e ruoli

| Ruolo | Responsabilita principali |
| --- | --- |
| `Buyer` | Consulta il catalogo, prepara carrelli e invia ordini entro i propri limiti. |
| `BuyerManager` | Gestisce gli utenti dell'azienda e approva gli ordini oltre soglia. |
| `SalesAgent` | Assiste i clienti assegnati, prepara offerte e ordini per loro conto. |
| `CatalogManager` | Gestisce prodotti, categorie, media, listini e promozioni. |
| `WarehouseManager` | Gestisce disponibilita, movimenti, riserve e spedizioni. |
| `Administrator` | Configura piattaforma, ruoli, integrazioni, audit e criteri globali. |

Il **guest checkout** e opzionale e disabilitato per impostazione predefinita. Quando abilitato, non applica listini o condizioni riservate alle aziende e richiede tutti i dati fiscali e di consegna necessari.

---

## 2. Architettura

### Diagramma strutturale

```text
+-------------------------------- Browser --------------------------------+
| Blazor WebAssembly Client                                               |
| Catalogo | Ricerca | Chat IA | Visti | Acquistati | Carrello | Account  |
+----------------------+-----------------------+---------------------------+
                       | HTTPS REST            | HTTPS SSE
                       v                       v
+---------------------- ASP.NET Core Server (.NET 10) --------------------+
| AuthN/AuthZ | Controllers /api/v1 | ProblemDetails | Rate Limiting       |
| Commerce Services | Search Service | AI Orchestrator | Event Dispatcher  |
+----------------------+-----------------------+---------------------------+
                       |                       |
             +---------+---------+     +-------+------------------+
             v                   v     v                          v
+------------------------+  +----------------------+  +--------------------+
| EF Core + SQL Server   |  | Search / Cache       |  | LLM Provider       |
| Catalogo, ordini, chat |  | Full-text, filtri    |  | OpenRouter/Cerebras|
+------------------------+  +----------------------+  +--------------------+
             |                   |
             v                   v
+-------------------------------------------------------------------------+
| Payment | Shipping | Email/SMS | Object Storage/CDN | Outbox Workers     |
+-------------------------------------------------------------------------+
```

### Stack tecnologico

| Componente | Tecnologia scelta |
| --- | --- |
| Frontend | Blazor WebAssembly su .NET 10 |
| Backend | ASP.NET Core Web API con Controllers su .NET 10 |
| ORM | Entity Framework Core |
| Database | Microsoft SQL Server |
| Real-time | SSE con `IAsyncEnumerable` e `HttpResponse.Body` |
| Ricerca | `ISearchService`, SQL Server Full-Text nell'MVP e adapter per motore dedicato |
| LLM Client | Semantic Kernel / `HttpClient` con OpenRouter o Cerebras |
| Grounding IA | Funzioni applicative su catalogo, ricerca, visualizzazioni e storico ordini |
| Deployment | Docker multi-stage e Docker Compose |

### Principi architetturali

- Il client non accede direttamente al database o ai provider esterni.
- I controller traducono HTTP in comandi/query applicativi e restituiscono DTO, mai entita EF Core.
- Il dominio contiene regole commerciali e non dipende da ASP.NET Core o EF Core.
- Le operazioni che modificano ordine, pagamento o scorte usano transazioni esplicite.
- Gli eventi destinati a sistemi esterni vengono registrati nella stessa transazione tramite **Transactional Outbox**.
- Le API sono versionate sotto `/api/v1`.
- Le date sono memorizzate in UTC con `datetime2`; valuta e fuso orario sono espliciti nei contratti.
- Le risorse appartenenti a un'organizzazione sono sempre filtrate e autorizzate lato server.
- L'LLM non accede direttamente a SQL Server: puo usare solo funzioni applicative in allowlist.

### Struttura della soluzione

```text
B2BCommerce/
|-- B2BCommerce.sln
|-- src/
|   |-- B2BCommerce.Client/          # Blazor WebAssembly
|   |   |-- Pages/
|   |   |-- Components/
|   |   |-- Layout/
|   |   |-- Services/
|   |   `-- wwwroot/
|   |-- B2BCommerce.Server/          # ASP.NET Core host e Web API
|   |   |-- Controllers/
|   |   |-- Authentication/
|   |   |-- Middleware/
|   |   `-- Program.cs
|   |-- B2BCommerce.Domain/          # Entita, value object, regole, eventi
|   |-- B2BCommerce.Application/     # Use case, validazione, AI orchestration
|   |-- B2BCommerce.Infrastructure/  # EF Core, ricerca, LLM e adapter esterni
|   `-- B2BCommerce.Contracts/       # DTO e contratti HTTP/SSE condivisi
|-- tests/
|   |-- B2BCommerce.UnitTests/
|   |-- B2BCommerce.IntegrationTests/
|   `-- B2BCommerce.E2ETests/
|-- docker-compose.yml
|-- Dockerfile
`-- README.md
```

### Autenticazione e sessione

- ASP.NET Core Identity gestisce utenti, password, lockout, recupero account e conferma email.
- Il server emette access token JWT a vita breve e refresh token ruotati e revocabili.
- I refresh token sono memorizzati solo come hash e associati a utente, dispositivo e scadenza.
- Le policy verificano ruolo, organizzazione attiva e permessi granulari.
- Social login Google, Apple e Facebook e previsto in roadmap tramite OpenID Connect/OAuth 2.0.
- Le azioni amministrative sensibili richiedono MFA e producono un record di audit.

---

## 3. Esperienza utente e funzionalita

### Navigazione e homepage

- Header con logo, ricerca, selettore organizzazione quando applicabile, account e carrello.
- Menu gerarchico per categorie e sottocategorie.
- Banner gestibili dall'amministrazione per promozioni, novita e bestseller.
- Layout responsive e mobile-first con navigazione accessibile da tastiera.
- Prezzi sempre accompagnati dall'indicazione IVA inclusa/esclusa e dalla valuta.

### Catalogo e ricerca

- Ricerca full-text tramite `ISearchService`, autocomplete e tolleranza agli errori.
- Ricerca per tipologia, categoria, utilizzo, compatibilita, marca e attributi tecnici.
- Filtri dinamici per categoria, marca, attributi, prezzo, disponibilita e valutazione.
- Ordinamento per rilevanza, prezzo, novita e vendite.
- Sezioni personalizzate "Visti di recente" e "Ultimi acquistati", filtrate per utente e organizzazione attiva.
- Riordino rapido partendo dagli ultimi prodotti acquistati, con prezzi e disponibilita sempre ricalcolati.
- URL leggibili, canonical URL, meta title, meta description, alt text, sitemap e dati Schema.org.
- Il catalogo pubblico Blazor WASM richiede una strategia di prerendering o pagine server-rendered per ottenere indicizzazione SEO completa; questa estensione e prevista nella fase SEO.

### Assistente prodotti IA

- Pannello chat Blazor WASM disponibile dal catalogo e dalla scheda prodotto.
- Risposte su caratteristiche, differenze, compatibilita, disponibilita e condizioni commerciali usando dati correnti del server.
- Ricerca conversazionale, ad esempio: "mostrami guanti antitaglio taglia L disponibili".
- Confronto tra prodotti e proposta di alternative quando un articolo non e disponibile.
- Possibilita di recuperare prodotti visti di recente e ultimi prodotti acquistati dall'utente o dall'organizzazione.
- Risposte con testo e schede prodotto strutturate contenenti `ProductId`, `VariantId`, motivazione e link.
- Nessuna modifica a carrello, ordine o account viene eseguita dalla chat nell'MVP.
- Quando il dato non e presente nelle fonti autorizzate, l'assistente dichiara di non poterlo confermare.

### Scheda prodotto

- Titolo, SKU, descrizione, specifiche, unita di misura e documenti scaricabili.
- Prezzo base, prezzo del listino cliente, sconto e prezzo precedente quando richiesto.
- Selettore varianti per attributi come taglia, colore o formato.
- Quantita minima, multiplo di acquisto e disponibilita per magazzino.
- Galleria immagini ottimizzate; video e vista 360 gradi in roadmap.
- Prodotti correlati, cross-selling, up-selling, recensioni e valutazione media.

### Account aziendale

- Profilo organizzazione con ragione sociale, partita IVA, codice fiscale e codice destinatario/PEC.
- Utenti multipli, inviti, ruoli, centri di costo e limiti di spesa.
- Indirizzi di fatturazione e spedizione riutilizzabili.
- Listino, condizioni di pagamento, plafond e credito disponibile.
- Storico ordini, documenti, tracking, riordino rapido e liste desideri.
- Workflow configurabile di approvazione per importo, centro di costo o ruolo.

### Carrello e checkout

- Side-cart aggiornato senza cambio pagina.
- Modifica delle quantita con verifica di minimo, multiplo e disponibilita.
- Ricalcolo server-side di prezzi, promozioni, IVA e spedizione a ogni modifica rilevante.
- Coupon e gift card validati sul server con periodo, utilizzi e ambito applicativo.
- Checkout in pochi passaggi: dati cliente, indirizzi, spedizione, pagamento e riepilogo.
- Supporto a corriere, punto di ritiro PUDO e Click & Collect tramite `IShippingProvider`.
- Pagamenti con carte, PayPal, Apple Pay, Google Pay, BNPL, bonifico e contrassegno tramite adapter.
- Nessun PAN, CVV o dato carta sensibile viene memorizzato dall'applicazione.

### Amministrazione e operativita

- CRUD catalogo con import/export CSV nell'MVP; Excel e API massive in roadmap.
- Gestione di categorie, attributi, varianti, media e contenuti SEO.
- Listini per organizzazione, gruppo cliente, mercato e intervallo temporale.
- Scorte multi-magazzino, soglie minime, movimenti, rettifiche e riserve.
- Ordini con stati `PendingApproval`, `PendingPayment`, `Paid`, `Processing`, `Shipped`, `Completed`, `Cancelled` e `Refunded`.
- Generazione di conferme ordine, fatture, note di credito, DDT ed etichette.
- Notifiche email/SMS in risposta a eventi, senza bloccare la transazione HTTP.
- Resi RMA con motivazione, autorizzazione, ricezione, rimborso o sostituzione.
- Dashboard con ordini, fatturato, prodotti sotto scorta, pagamenti falliti e import in corso.

---

## 4. Modello dati SQL Server ed EF Core

### Convenzioni comuni

- Chiavi primarie applicative `uniqueidentifier` generate lato applicazione.
- Campi temporali `CreatedAtUtc`, `UpdatedAtUtc` e, dove previsto, `DeletedAtUtc`.
- Cancellazione logica per dati anagrafici e catalogo; ordini e documenti non vengono cancellati.
- Colonna `rowversion` sulle entita soggette a modifiche concorrenti.
- Importi totali: `decimal(18,2)`; prezzi unitari: `decimal(18,4)`; quantita: `decimal(18,3)`.
- Codici valuta ISO 4217 in `char(3)` e codici paese ISO 3166-1 alpha-2 in `char(2)`.
- SKU, email normalizzate, codici coupon e numeri documento usano indici univoci coerenti con il relativo ambito.

### Identita B2B

| Tabella | Dati e relazioni principali |
| --- | --- |
| `Organizations` | Ragione sociale, identificativi fiscali, stato verifica, gruppo cliente, listino predefinito, plafond e condizioni di pagamento. |
| `OrganizationUsers` | Relazione molti-a-molti tra Identity User e organizzazione, ruolo aziendale, stato invito e limite di spesa. |
| `CustomerGroups` | Segmentazione commerciale e riferimenti a politiche/listini predefiniti. |
| `Addresses` | Indirizzi tipizzati collegati a organizzazione o ordine; gli ordini conservano anche uno snapshot. |

Vincoli principali:

- `Organizations(VatNumber, CountryCode)` univoco quando la partita IVA e valorizzata.
- `OrganizationUsers(OrganizationId, UserId)` univoco.
- Un utente puo appartenere a piu organizzazioni, ma ogni richiesta dichiara una sola organizzazione attiva.

### Catalogo

| Tabella | Dati e relazioni principali |
| --- | --- |
| `Categories` | Gerarchia tramite `ParentCategoryId`, slug, stato e ordinamento. |
| `Brands` | Nome e slug univoci, descrizione e media. |
| `Products` | Prodotto commerciale, brand, categoria primaria, stato, contenuti e dati SEO. |
| `ProductCategories` | Relazione molti-a-molti tra prodotti e categorie. |
| `ProductVariants` | SKU, barcode, unita di misura, peso, dimensioni, minimi e multipli di acquisto. |
| `ProductMedia` | URL object storage/CDN, tipo, alt text e ordinamento. |
| `Attributes` | Definizione di attributi filtrabili e/o usati per varianti. |
| `AttributeValues` | Valori disponibili per attributo. |
| `VariantAttributeValues` | Associazione tra variante e valori che la identificano. |

Vincoli principali:

- `Products(Slug)` univoco tra i prodotti non eliminati.
- `ProductVariants(Sku)` e `ProductVariants(Barcode)` univoci quando valorizzati.
- `Categories(ParentCategoryId, Slug)` univoco per livello.
- Una combinazione di valori variante non puo essere duplicata nello stesso prodotto.

### Prezzi e promozioni

| Tabella | Dati e relazioni principali |
| --- | --- |
| `PriceLists` | Nome, valuta, mercato, validita e priorita. |
| `PriceListEntries` | Variante, listino, prezzo, quantita minima e intervallo temporale. |
| `Promotions` | Regola promozionale, priorita, cumulabilita e validita. |
| `PromotionTargets` | Prodotti, categorie, brand o gruppi cliente inclusi/esclusi. |
| `Coupons` | Codice, promozione, limiti globali/per cliente e stato. |
| `CouponRedemptions` | Utilizzo del coupon associato a carrello, ordine e cliente. |

La risoluzione prezzo avviene sul server in quest'ordine: listino esplicito dell'organizzazione, listino del gruppo cliente, listino di mercato, listino pubblico. Le promozioni applicabili vengono valutate dopo il prezzo di listino e registrate come righe di aggiustamento nel carrello e nell'ordine.

### Inventario

| Tabella | Dati e relazioni principali |
| --- | --- |
| `Warehouses` | Magazzino, indirizzo, fuso orario e stato. |
| `InventoryStocks` | Variante e magazzino, quantita fisica, riservata e disponibile calcolabile. |
| `InventoryMovements` | Registro append-only di carichi, scarichi, rettifiche e trasferimenti. |
| `InventoryReservations` | Riserva temporanea per carrello/checkout o definitiva per ordine, con scadenza. |

Vincoli principali:

- `InventoryStocks(WarehouseId, ProductVariantId)` univoco.
- Quantita fisica e riservata non possono essere negative.
- Aggiornamenti scorte protetti da `rowversion` e retry limitato su conflitto.
- Un worker rilascia le prenotazioni scadute in modo idempotente.

### Carrelli e ordini

| Tabella | Dati e relazioni principali |
| --- | --- |
| `Carts` | Organizzazione/utente o sessione guest, valuta, stato e scadenza. |
| `CartItems` | Variante, quantita e metadati; prezzi e totali vengono sempre ricalcolati. |
| `CartAdjustments` | Sconti, coupon, spedizione e altre rettifiche calcolate. |
| `Orders` | Numero ordine, cliente, stato, valuta, totali, condizioni e snapshot indirizzi. |
| `OrderItems` | Snapshot immutabile di SKU, descrizione, quantita, prezzo, sconto e aliquota IVA. |
| `OrderStatusHistory` | Transizioni di stato con autore, data e motivazione. |
| `OrderApprovals` | Richieste e decisioni del workflow di approvazione. |

Vincoli principali:

- `Orders(OrderNumber)` univoco.
- `CartItems(CartId, ProductVariantId)` univoco salvo righe con configurazioni distinte.
- Una transizione di stato deve rispettare la macchina a stati applicativa.
- I totali dell'ordine sono snapshot e non cambiano quando vengono modificati catalogo o listino.

### Pagamenti, spedizioni e documenti

| Tabella | Dati e relazioni principali |
| --- | --- |
| `Payments` | Ordine, provider, metodo, importo, valuta e stato aggregato. |
| `PaymentTransactions` | Autorizzazioni, acquisizioni, rimborsi e fallimenti con riferimento provider. |
| `Shipments` | Ordine, provider, servizio, stato, tracking e indirizzo snapshot. |
| `ShipmentItems` | Quantita delle righe ordine incluse nella spedizione. |
| `ShipmentEvents` | Cronologia tracking normalizzata. |
| `Invoices` | Numero, tipo, imponibile, IVA, totale, stato e riferimento al documento immutabile. |

- `PaymentTransactions(Provider, ProviderTransactionId)` e univoco.
- I webhook usano identificatore evento provider univoco per evitare elaborazioni duplicate.
- Un ordine puo avere piu pagamenti, spedizioni e documenti.

### Relazione cliente, compliance e affidabilita

| Tabella | Dati e relazioni principali |
| --- | --- |
| `Wishlists`, `WishlistItems` | Liste personali o aziendali e relative varianti. |
| `Reviews` | Valutazione, testo, moderazione e indicazione acquisto verificato. |
| `ProductViewEvents` | Ultime visualizzazioni per utente/sessione, organizzazione, prodotto e variante. |
| `ChatConversations` | Conversazione dell'assistente associata a utente, organizzazione e stato. |
| `ChatMessages` | Messaggi utente/assistente, riferimenti ai prodotti proposti, token e timestamp. |
| `ReturnRequests`, `ReturnItems` | RMA, motivo, stato, quantita, esito e rimborso collegato. |
| `LoyaltyAccounts`, `LoyaltyTransactions` | Saldo punti e registro append-only, introdotti in roadmap. |
| `Consents` | Finalita, versione informativa, stato, timestamp e prova del consenso. |
| `AuditLogs` | Attore, organizzazione, azione, risorsa, esito e metadati non sensibili. |
| `OutboxMessages` | Evento serializzato, data creazione, tentativi, elaborazione ed errore. |
| `IdempotencyRecords` | Chiave, ambito, hash richiesta, stato e risposta memorizzata. |

- La lista "Visti di recente" usa `ProductViewEvents`, con retention configurabile e consenso quando richiesto.
- La lista "Ultimi acquistati" viene derivata da `Orders` e `OrderItems` completati, senza duplicare dati commerciali.
- La cronologia chat ha retention configurabile e non contiene prompt di sistema, secret o payload completi dei provider.
- `ProductViewEvents(UserId, OrganizationId, ViewedAtUtc)` supporta il recupero cronologico; eventi ripetuti possono essere compattati per prodotto.
- `ChatMessages(ConversationId, CreatedAtUtc)` supporta la lettura ordinata della cronologia.

### ApplicationDbContext

```csharp
public sealed class ApplicationDbContext : IdentityDbContext<ApplicationUser, ApplicationRole, Guid>
{
    public DbSet<Organization> Organizations => Set<Organization>();
    public DbSet<OrganizationUser> OrganizationUsers => Set<OrganizationUser>();
    public DbSet<CustomerGroup> CustomerGroups => Set<CustomerGroup>();
    public DbSet<Address> Addresses => Set<Address>();

    public DbSet<Category> Categories => Set<Category>();
    public DbSet<Brand> Brands => Set<Brand>();
    public DbSet<Product> Products => Set<Product>();
    public DbSet<ProductVariant> ProductVariants => Set<ProductVariant>();
    public DbSet<ProductMedia> ProductMedia => Set<ProductMedia>();
    public DbSet<AttributeDefinition> Attributes => Set<AttributeDefinition>();
    public DbSet<AttributeValue> AttributeValues => Set<AttributeValue>();

    public DbSet<PriceList> PriceLists => Set<PriceList>();
    public DbSet<PriceListEntry> PriceListEntries => Set<PriceListEntry>();
    public DbSet<Promotion> Promotions => Set<Promotion>();
    public DbSet<Coupon> Coupons => Set<Coupon>();

    public DbSet<Warehouse> Warehouses => Set<Warehouse>();
    public DbSet<InventoryStock> InventoryStocks => Set<InventoryStock>();
    public DbSet<InventoryMovement> InventoryMovements => Set<InventoryMovement>();
    public DbSet<InventoryReservation> InventoryReservations => Set<InventoryReservation>();

    public DbSet<Cart> Carts => Set<Cart>();
    public DbSet<CartItem> CartItems => Set<CartItem>();
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<OrderItem> OrderItems => Set<OrderItem>();
    public DbSet<OrderStatusHistory> OrderStatusHistory => Set<OrderStatusHistory>();

    public DbSet<Payment> Payments => Set<Payment>();
    public DbSet<PaymentTransaction> PaymentTransactions => Set<PaymentTransaction>();
    public DbSet<Shipment> Shipments => Set<Shipment>();
    public DbSet<ShipmentEvent> ShipmentEvents => Set<ShipmentEvent>();
    public DbSet<Invoice> Invoices => Set<Invoice>();

    public DbSet<Wishlist> Wishlists => Set<Wishlist>();
    public DbSet<Review> Reviews => Set<Review>();
    public DbSet<ProductViewEvent> ProductViewEvents => Set<ProductViewEvent>();
    public DbSet<ChatConversation> ChatConversations => Set<ChatConversation>();
    public DbSet<ChatMessage> ChatMessages => Set<ChatMessage>();
    public DbSet<ReturnRequest> ReturnRequests => Set<ReturnRequest>();
    public DbSet<ReturnItem> ReturnItems => Set<ReturnItem>();
    public DbSet<Consent> Consents => Set<Consent>();
    public DbSet<AuditLog> AuditLogs => Set<AuditLog>();
    public DbSet<OutboxMessage> OutboxMessages => Set<OutboxMessage>();
    public DbSet<IdempotencyRecord> IdempotencyRecords => Set<IdempotencyRecord>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(ApplicationDbContext).Assembly);
    }
}
```

Ogni entita dispone di una classe `IEntityTypeConfiguration<T>` dedicata. I filtri globali di cancellazione logica vengono applicati solo alle entita previste e non devono nascondere righe storiche di ordini, pagamenti, inventario o audit.

---

## 5. API e contratti

### Convenzioni HTTP

- Base path: `/api/v1`.
- JSON in `camelCase`; timestamp ISO 8601 UTC; valuta sempre esplicita.
- Errori RFC 9457 tramite `ProblemDetails`, con `traceId`, codice applicativo ed errori di validazione.
- Liste paginate con `page`, `pageSize`, `sort` e filtri espliciti; `pageSize` ha un limite server-side.
- `ETag` o token `rowVersion` per gli aggiornamenti concorrenti dall'amministrazione.
- Header `Idempotency-Key` obbligatorio per checkout, creazione pagamento, rimborso e operazioni webhook interne.
- I dati restituiti sono limitati all'organizzazione attiva e ai permessi dell'utente.

### Endpoint principali

| Area | Endpoint principali |
| --- | --- |
| Autenticazione | `POST /auth/login`, `/auth/refresh`, `/auth/logout`, `/auth/forgot-password` |
| Organizzazioni | `GET/POST /organizations`, `GET/PUT /organizations/{id}`, `/members`, `/invitations`, `/approvals` |
| Catalogo | `GET /catalog/categories`, `/catalog/products`, `/catalog/products/{slug}`, `/catalog/brands` |
| Ricerca | `GET /search`, `GET /search/suggestions`, `GET /products/recently-viewed`, `GET /products/recently-purchased` |
| Assistente IA | `POST /assistant/chat`, `GET /assistant/conversations`, `GET/DELETE /assistant/conversations/{id}` |
| Prezzi | `GET /prices/{variantId}`, `GET/POST /admin/price-lists`, `/admin/promotions`, `/admin/coupons` |
| Inventario | `GET /inventory/availability`, `GET/POST /admin/warehouses`, `/admin/inventory/movements` |
| Carrello | `GET/POST /carts`, `POST /carts/{id}/items`, `PATCH/DELETE /carts/{id}/items/{itemId}`, `/coupon` |
| Checkout | `POST /checkout/quote`, `POST /checkout/confirm` |
| Ordini | `GET /orders`, `GET /orders/{id}`, `POST /orders/{id}/cancel`, `/approve`, `/reject`, `/reorder` |
| Pagamenti | `POST /payments`, `GET /payments/{id}`, `POST /payments/{id}/refund`, `/webhooks/{provider}` |
| Spedizioni | `GET /shipping/options`, `GET /shipments/{id}`, `POST /shipping/webhooks/{provider}` |
| Resi | `GET/POST /returns`, `GET /returns/{id}`, `POST /returns/{id}/submit` |
| Admin | `/admin/products`, `/admin/imports`, `/admin/orders`, `/admin/reviews`, `/admin/audit` |
| Eventi | `GET /events` |

### DTO essenziali

```csharp
public sealed record MoneyDto(decimal Amount, string Currency);

public sealed record PagedResult<T>(
    IReadOnlyList<T> Items,
    int Page,
    int PageSize,
    int TotalCount);

public sealed record CheckoutRequest(
    Guid CartId,
    Guid BillingAddressId,
    Guid ShippingAddressId,
    string ShippingMethodCode,
    string PaymentMethodCode,
    string? PurchaseOrderNumber,
    string? Notes);

public sealed record CheckoutResult(
    Guid OrderId,
    string OrderNumber,
    string OrderStatus,
    MoneyDto Total,
    PaymentActionDto? NextPaymentAction);

public sealed record CommerceEventDto<T>(
    Guid EventId,
    string EventType,
    DateTimeOffset OccurredAtUtc,
    T Data);

public sealed record ProductAssistantRequest(
    Guid? ConversationId,
    string Message,
    Guid? CurrentProductId);

public sealed record ProductAssistantResponse(
    Guid ConversationId,
    string Message,
    IReadOnlyList<ProductSuggestionDto> Products,
    IReadOnlyList<AppliedFilterDto> AppliedFilters);
```

### Flusso checkout

```text
[Client] -- POST /checkout/quote --> [Pricing + Tax + Shipping]
   |                                      |
   |<---- Totali, disponibilita, TTL -----+
   |
   +-- POST /checkout/confirm + Idempotency-Key
                          |
                          v
                 [Transazione SQL Server]
                 - valida carrello e quote
                 - acquisisce/aggiorna riserve
                 - crea ordine e snapshot
                 - registra richiesta pagamento
                 - registra eventi Outbox
                          |
                          v
               [Payment adapter / termine B2B]
                          |
                          v
                [Worker Outbox + notifiche]
```

La stessa `Idempotency-Key` con lo stesso payload restituisce la risposta precedente. La stessa chiave con payload diverso restituisce `409 Conflict`. Un fallimento del pagamento non duplica l'ordine e mantiene uno stato recuperabile secondo il metodo scelto.

### Interfacce per integrazioni

```csharp
public interface IPaymentGateway
{
    Task<PaymentSessionResult> CreateSessionAsync(PaymentSessionRequest request, CancellationToken ct);
    Task<RefundResult> RefundAsync(RefundRequest request, CancellationToken ct);
    Task<PaymentWebhookEvent> ParseWebhookAsync(HttpRequest request, CancellationToken ct);
}

public interface IShippingProvider
{
    Task<IReadOnlyList<ShippingOption>> GetOptionsAsync(ShippingQuoteRequest request, CancellationToken ct);
    Task<ShipmentResult> CreateShipmentAsync(CreateShipmentRequest request, CancellationToken ct);
    Task<TrackingResult> GetTrackingAsync(string trackingNumber, CancellationToken ct);
}

public interface INotificationService
{
    Task SendAsync(NotificationMessage message, CancellationToken ct);
}

public interface ISearchService
{
    Task<SearchResult> SearchAsync(SearchRequest request, CancellationToken ct);
    Task<IReadOnlyList<SearchSuggestion>> SuggestAsync(string query, CancellationToken ct);
}

public interface ILlmClient
{
    Task<LlmResponse> CompleteAsync(LlmRequest request, CancellationToken ct);
}

public interface IProductAssistantService
{
    Task<ProductAssistantResponse> AskAsync(
        ProductAssistantRequest request,
        AssistantUserContext userContext,
        CancellationToken ct);
}

public interface IDocumentGenerator
{
    Task<GeneratedDocument> GenerateAsync(DocumentRequest request, CancellationToken ct);
}
```

---

## 6. Assistente LLM e ricerca personalizzata

### Responsabilita

L'assistente aiuta l'utente a trovare e comprendere i prodotti, ma non sostituisce i servizi di catalogo, pricing o inventario. Semantic Kernel orchestra il modello e le funzioni applicative; `ILlmClient` consente di usare OpenRouter, Cerebras o un mock locale senza modificare i casi d'uso.

Funzioni autorizzate esposte all'orchestratore:

- `SearchProducts`: ricerca per testo, tipologia, categoria, marca, attributi, fascia prezzo e disponibilita.
- `GetProductDetails`: recupera descrizione, specifiche, varianti e documentazione.
- `CompareProducts`: restituisce un confronto strutturato di attributi presenti nel catalogo.
- `GetRecentlyViewedProducts`: legge le ultime visualizzazioni dell'utente corrente.
- `GetRecentlyPurchasedProducts`: ricava gli ultimi articoli da ordini autorizzati e completati.
- `GetCustomerPriceAndAvailability`: applica listino e organizzazione attivi al prodotto selezionato.

Nessuna funzione consente SQL arbitrario, accesso a dati di un'altra organizzazione o scrittura su carrello e ordini. Prezzi, scorte e condizioni commerciali mostrati nella risposta provengono sempre dai servizi applicativi dopo il completamento LLM.

### Flusso chat e ricerca prodotti

```text
[Utente] --> [Chat Panel Blazor WASM]
                    |
                    v
          POST /api/v1/assistant/chat
                    |
                    v
     [AssistantController + autorizzazione]
                    |
                    +--> carica conversazione autorizzata
                    +--> applica organizzazione e listino attivi
                    +--> limita cronologia e dati personali
                    |
                    v
       [ProductAssistantService / Semantic Kernel]
                    |
                    +--> SearchProducts(tipo, attributi, filtri)
                    +--> GetProductDetails(productIds)
                    +--> GetRecentlyViewedProducts(userId)
                    +--> GetRecentlyPurchasedProducts(organizationId)
                    +--> GetCustomerPriceAndAvailability(variantIds)
                    |
                    v
          [OpenRouter / Cerebras LLM]
                    |
                    v  Structured JSON
       {
         "message": "Ho trovato tre dispositivi compatibili.",
         "products": [
           {
             "productId": "...",
             "variantId": "...",
             "reason": "Disponibile e conforme ai filtri richiesti"
           }
         ],
         "appliedFilters": [
           { "name": "type", "value": "dispositivo industriale" }
         ]
       }
                    |
                    v
       [Validazione riferimenti e dati aggiornati]
                    |
                    +--> salva cronologia consentita in SQL Server
                    +--> restituisce testo + schede prodotto al client
```

### Regole di grounding e affidabilita

- Il prompt di sistema stabilisce che il modello deve usare le funzioni disponibili per affermazioni su catalogo, prezzi, scorte e acquisti.
- Gli ID prodotto restituiti dal modello vengono validati e ricaricati dal database prima della risposta HTTP.
- Il testo generato non puo sovrascrivere prezzi, disponibilita o policy commerciali calcolate dal server.
- Il contenuto del catalogo e trattato come dato non attendibile per mitigare prompt injection nei testi prodotto.
- Il numero di tool call, token, prodotti e messaggi storici e limitato per richiesta.
- Timeout, cancellazione, retry prudente e circuit breaker proteggono l'API dal provider LLM.
- In caso di provider non disponibile, la ricerca tradizionale resta funzionante e l'API restituisce un errore gestito.
- Il mock LLM produce risposte deterministiche per sviluppo e test automatici.

### Configurazione

`appsettings.json` contiene solo valori non sensibili:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": ""
  },
  "AI": {
    "Provider": "OpenRouter",
    "Endpoint": "https://openrouter.ai/api/v1",
    "Model": "openai/gpt-oss-120b",
    "LlmMock": false,
    "MaxOutputTokens": 1200,
    "MaxToolCalls": 6,
    "ConversationHistoryLimit": 12,
    "RequestTimeoutSeconds": 30
  },
  "ProductHistory": {
    "RecentlyViewedLimit": 20,
    "RecentlyPurchasedLimit": 20,
    "ViewRetentionDays": 90
  }
}
```

Valori sensibili e configurazione dell'ambiente vengono forniti separatamente:

- `ConnectionStrings__DefaultConnection`
- `AI__ApiKey`
- `AI__Provider`
- `AI__Endpoint`
- `AI__Model`
- `AI__LlmMock`

Le chiavi OpenRouter/Cerebras non vengono inviate al client Blazor, salvate nel database o inserite in `appsettings.json` versionato.

---

## 7. Server-Sent Events

SSE viene usato per eventi unidirezionali che non richiedono un canale WebSocket:

- `inventory.changed`: disponibilita di una variante osservata dal client.
- `order.status.changed`: avanzamento di un ordine autorizzato per l'utente.
- `shipment.tracking.changed`: nuovo evento di tracking.
- `import.progress.changed`: avanzamento di un'importazione amministrativa.
- `admin.notification.created`: avviso operativo riservato ai ruoli amministrativi.

Gli eventi non sostituiscono il database come fonte autorevole. Dopo una riconnessione il client ricarica la risorsa interessata tramite REST. Il server invia un heartbeat periodico, supporta `Last-Event-ID` quando e disponibile una retention breve e interrompe immediatamente lo stream alla revoca della sessione.

```csharp
[Authorize]
[ApiController]
[Route("api/v1/events")]
public sealed class EventsController(ICommerceEventStream eventStream) : ControllerBase
{
    [HttpGet]
    public async Task Get(CancellationToken cancellationToken)
    {
        Response.ContentType = "text/event-stream";
        Response.Headers.CacheControl = "no-cache, no-store";
        Response.Headers.Connection = "keep-alive";
        Response.Headers.Append("X-Accel-Buffering", "no");

        var context = CommerceEventContext.From(User, Request.Headers.LastEventId);

        await foreach (var commerceEvent in eventStream.SubscribeAsync(context, cancellationToken))
        {
            await Response.WriteAsync($"id: {commerceEvent.EventId}\n", cancellationToken);
            await Response.WriteAsync($"event: {commerceEvent.EventType}\n", cancellationToken);
            await Response.WriteAsync($"data: {commerceEvent.JsonPayload}\n\n", cancellationToken);
            await Response.Body.FlushAsync(cancellationToken);
        }
    }
}
```

In produzione, la distribuzione tra piu istanze usa un backplane o message broker. Nessun evento contiene dati di altre organizzazioni o informazioni di pagamento sensibili.

---

## 8. Sicurezza, privacy e normativa

### Sicurezza applicativa

- HTTPS obbligatorio, HSTS in produzione e cookie con attributi appropriati dove utilizzati.
- Policy di autorizzazione per ruolo, organizzazione, proprieta della risorsa e azione.
- Validazione server-side di tutti i comandi; encoding dell'output e Content Security Policy.
- Protezione CSRF per endpoint che usano cookie; token bearer conservati con strategia che minimizzi l'esposizione a XSS.
- Rate limiting distinto per login, ricerca, checkout, webhook e API amministrative.
- Secret in secret store/orchestratore, mai nel repository o nelle immagini Docker.
- Logging strutturato senza password, token, PAN, CVV o dati personali non necessari.
- Prompt, risposte e tool call LLM vengono filtrati nei log; dati personali e condizioni commerciali non sono inviati al provider se non necessari.
- Il server applica difese contro prompt injection, output non valido, riferimenti prodotto inesistenti e accesso cross-tenant tramite tool.
- Scansione dipendenze, immagini container e secret nella pipeline CI.
- Backup cifrati, restore testati e principio del minimo privilegio per SQL Server.

### Pagamenti e antifrode

- L'acquisizione dei dati carta avviene sulle componenti/token del provider certificato.
- 3D Secure e Strong Customer Authentication vengono delegati al gateway quando richiesti.
- Webhook verificati tramite firma, timestamp, allowlist quando supportata e idempotenza.
- Segnali antifrode: frequenza tentativi, incongruenza paese/indirizzo, importo, account nuovo e risposte provider.
- La conformita PCI-DSS dipende dal flusso e dai provider scelti e deve essere validata prima della produzione.

### GDPR e trasparenza

- Consenso separato per finalita non necessarie e storico della versione dell'informativa.
- Funzioni per accesso, rettifica, portabilita e cancellazione/anomizzazione compatibile con obblighi fiscali.
- Politiche di retention per account, audit, ordini, documenti, log e carrelli abbandonati.
- Cookie banner configurabile e blocco preventivo dei tracker non necessari.
- Prezzo precedente, periodo promozionale e condizioni dello sconto registrati per supportare la Direttiva Omnibus.
- Privacy Policy, Terms & Conditions e testi legali sono versionati e approvati da professionisti competenti.

---

## 9. Prestazioni, infrastruttura e deployment

### Prestazioni

- Lazy loading degli assembly Blazor e suddivisione delle aree amministrative.
- Immagini responsive in formati moderni, object storage e CDN.
- Cache per categorie, contenuti, configurazioni e listini pubblici; prezzi cliente e scorte usano chiavi e TTL prudenti.
- Query EF Core proiettate direttamente in DTO, `AsNoTracking` per letture e paginazione obbligatoria.
- Indici verificati tramite piani di esecuzione sulle query critiche.
- Compressione HTTP, output caching solo per contenuti non personalizzati e invalidazione guidata da eventi.
- Core Web Vitals monitorati su dispositivi mobili reali; budget prestazionali nella pipeline.

### Scalabilita e resilienza

- API stateless scalabili orizzontalmente; stato condiviso in SQL Server e cache distribuita.
- Timeout, retry con backoff e circuit breaker solo su operazioni esterne idempotenti.
- Outbox worker separabile dall'API per assorbire picchi di notifiche e integrazioni.
- Import ed elaborazioni documentali eseguiti in background con avanzamento SSE.
- Health check distinti per liveness e readiness.
- Metriche per latenza, errori, checkout, pagamenti, webhook, scorte e coda Outbox.
- Metriche LLM per latenza, errori, token, tool call, fallback e costo stimato, senza registrare il contenuto sensibile dei prompt.

### Dockerfile multi-stage (.NET 10)

```dockerfile
# Stage 1: restore e publish di Web API + Blazor WebAssembly
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

COPY ["src/B2BCommerce.Server/B2BCommerce.Server.csproj", "src/B2BCommerce.Server/"]
COPY ["src/B2BCommerce.Client/B2BCommerce.Client.csproj", "src/B2BCommerce.Client/"]
COPY ["src/B2BCommerce.Domain/B2BCommerce.Domain.csproj", "src/B2BCommerce.Domain/"]
COPY ["src/B2BCommerce.Application/B2BCommerce.Application.csproj", "src/B2BCommerce.Application/"]
COPY ["src/B2BCommerce.Infrastructure/B2BCommerce.Infrastructure.csproj", "src/B2BCommerce.Infrastructure/"]
COPY ["src/B2BCommerce.Contracts/B2BCommerce.Contracts.csproj", "src/B2BCommerce.Contracts/"]

RUN dotnet restore "src/B2BCommerce.Server/B2BCommerce.Server.csproj"

COPY . .
WORKDIR "/src/src/B2BCommerce.Server"
RUN dotnet publish "B2BCommerce.Server.csproj" \
    --configuration Release \
    --output /app/publish \
    /p:UseAppHost=false

# Stage 2: immagine runtime
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
WORKDIR /app
EXPOSE 8080
ENV ASPNETCORE_URLS=http://+:8080

COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "B2BCommerce.Server.dll"]
```

Il server pubblica le API e i file statici del client Blazor WASM. Docker Compose espone l'applicazione su `http://localhost:8000`, mappando la porta host `8000` sulla porta container `8080`.

### Docker Compose locale

```yaml
services:
  app:
    build: .
    environment:
      ASPNETCORE_ENVIRONMENT: Development
      ConnectionStrings__DefaultConnection: ${SQL_CONNECTION_STRING}
      Jwt__SigningKey: ${JWT_SIGNING_KEY}
      AI__Provider: ${AI_PROVIDER:-OpenRouter}
      AI__Endpoint: ${AI_ENDPOINT:-https://openrouter.ai/api/v1}
      AI__Model: ${AI_MODEL:-openai/gpt-oss-120b}
      AI__ApiKey: ${AI_API_KEY}
      AI__LlmMock: ${AI_LLM_MOCK:-false}
    ports:
      - "8000:8080"
    depends_on:
      sqlserver:
        condition: service_healthy

  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      ACCEPT_EULA: "Y"
      MSSQL_SA_PASSWORD: ${MSSQL_SA_PASSWORD}
    volumes:
      - sql-data:/var/opt/mssql
    healthcheck:
      test: ["CMD-SHELL", "/opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P '$$MSSQL_SA_PASSWORD' -C -Q 'SELECT 1'"]
      interval: 10s
      timeout: 5s
      retries: 10

volumes:
  sql-data:
```

Le password presenti nell'esempio sono riferimenti a variabili e devono essere fornite tramite `.env` locale escluso da Git o tramite secret manager. Produzione e staging usano configurazione e credenziali distinte.

---

## 10. Piano di realizzazione

### Fase 0 - Fondazioni

- Creazione soluzione .NET 10, pipeline CI, convenzioni e ambienti Docker.
- Identity, JWT, ruoli, organizzazioni e isolamento multi-tenant applicativo.
- EF Core, migrazione iniziale, seed minimo e test di integrazione SQL Server.
- Logging, `ProblemDetails`, health check, audit e struttura Outbox.

### Fase 1 - MVP commerciale

- Catalogo gerarchico, prodotti, varianti, immagini e ricerca di base.
- Ricerca per tipologia e attributi, prodotti visti di recente e ultimi prodotti acquistati.
- Assistente prodotti con Semantic Kernel, provider LLM configurabile, tool read-only e mock deterministico.
- Organizzazioni, utenti, indirizzi e listini personalizzati.
- Inventario multi-magazzino, disponibilita e riserve.
- Carrello, calcolo prezzi/IVA/spedizione e coupon essenziali.
- Checkout idempotente, ordini, bonifico e un gateway carta sandbox.
- Storico ordini, tracking di base, notifiche email e SSE stato ordine.
- Admin per catalogo, CSV, listini, scorte e ordini.

### Fase 2 - Operativita avanzata

- Workflow approvazioni, agenti commerciali, plafond e condizioni di pagamento.
- Multi-spedizione, PUDO, Click & Collect e provider logistici aggiuntivi.
- Fatture, note di credito, DDT, etichette e procedura RMA completa.
- PayPal, wallet, BNPL, rimborsi e antifrode avanzata.
- Autocomplete con tolleranza errori e motore di ricerca dedicato.
- Confronti IA avanzati, suggerimenti di alternative e valutazione della qualita delle risposte.

### Fase 3 - Crescita

- Social login, wishlist condivise, recensioni e loyalty.
- Carrelli abbandonati, campagne, segmentazione e marketing automation.
- Media video/360 gradi, import Excel/API e sincronizzazione ERP/PIM.
- SEO con prerendering/server rendering delle pagine pubbliche.
- Ottimizzazione per picchi, backplane SSE e servizi gestiti.

---

## 11. Strategia di test e criteri di accettazione

### Test automatici

- **Unit test**: pricing, promozioni, IVA, transizioni ordine, limiti di spesa, scadenza riserve e autorizzazioni.
- **Integration test**: API con `WebApplicationFactory`, SQL Server reale in container, migrazioni e vincoli.
- **Contract test**: gateway pagamenti, spedizioni, notifiche, ricerca e webhook firmati.
- **AI test**: tool selection, output strutturato, grounding, riferimenti prodotto validi, prompt injection, timeout e fallback provider.
- **Concurrency test**: due checkout sull'ultima disponibilita non possono vendere piu della quantita disponibile.
- **End-to-end Playwright**: catalogo, login, carrello, checkout, area ordine, amministrazione e viewport mobile.
- **Security test**: isolamento tra organizzazioni, escalation ruoli, rate limit, token scaduti e input malevoli.
- **Performance test**: ricerca, dettaglio prodotto, ricalcolo carrello, checkout e connessioni SSE durante un picco.
- **Privacy test**: conversazioni, visualizzazioni e ultimi acquisti non attraversano i confini tra utenti e organizzazioni.

### Scenari minimi di accettazione

1. Un utente aziendale accede e vede esclusivamente organizzazioni e dati autorizzati.
2. Due organizzazioni vedono prezzi diversi per la stessa variante secondo il proprio listino.
3. Il carrello rifiuta quantita inferiori al minimo o non conformi al multiplo di acquisto.
4. Una riserva riduce la disponibilita e viene rilasciata alla scadenza senza duplicazioni.
5. Due richieste checkout con la stessa chiave e payload producono un solo ordine.
6. Un pagamento fallito non crea addebiti o ordini duplicati e puo essere ritentato in sicurezza.
7. Il cambio stato ordine viene notificato tramite SSE solo agli utenti autorizzati.
8. Un `Buyer` non puo approvare il proprio ordine quando la policy richiede un `BuyerManager`.
9. Un reso non puo superare la quantita consegnata e genera il rimborso corretto.
10. Un amministratore puo importare un CSV e ricevere avanzamento, errori di riga e riepilogo finale.
11. Le modifiche concorrenti alle scorte restituiscono un conflitto gestito e non producono valori negativi.
12. Il flusso principale e utilizzabile su mobile senza sovrapposizioni o perdita di funzionalita.
13. Una ricerca per tipologia restituisce solo prodotti coerenti con categoria e attributi richiesti.
14. "Visti di recente" rispetta utente, organizzazione, ordine temporale, retention e limite configurato.
15. "Ultimi acquistati" include solo ordini validi e ricalcola prezzo e disponibilita correnti prima del riordino.
16. L'assistente risponde con prodotti realmente esistenti e non inventa prezzo, scorta o specifiche mancanti.
17. Un prompt non puo leggere cataloghi riservati, conversazioni o ordini di un'altra organizzazione.
18. Con provider LLM indisponibile, catalogo e ricerca tradizionale continuano a funzionare e la chat mostra un errore recuperabile.

### Definition of Done

- Build e test automatici superati in CI.
- Migrazioni applicabili su database vuoto e aggiornabile dalla versione precedente.
- Nessun secret o dato di pagamento sensibile nel codice, nei log o nel repository.
- OpenAPI aggiornata e contratti client rigenerati/verificati.
- Audit, metriche e log presenti per le operazioni critiche.
- Accessibilita di base verificata secondo WCAG 2.2 AA sui flussi principali.
- Criteri di accettazione della fase soddisfatti in ambiente staging.

---

## 12. Assunzioni e decisioni

- Il prodotto e **B2B-first**; il guest checkout e una funzione configurabile e non eredita condizioni aziendali.
- SQL Server e la fonte autorevole per dati transazionali; cache e motore di ricerca sono ricostruibili.
- I file multimediali e i PDF sono archiviati in object storage e distribuiti tramite CDN.
- La fiscalita iniziale copre un mercato e una valuta configurabili; multi-country e multi-currency richiedono regole e test dedicati.
- I prezzi finali, l'IVA e la disponibilita vengono sempre riconfermati dal server al checkout.
- Gli ordini e i documenti conservano snapshot immutabili per garantire la correttezza storica.
- Provider di pagamento, spedizione, ricerca e notifiche vengono scelti in fase di implementazione senza modificare i contratti applicativi.
- Il provider LLM e sostituibile tramite `ILlmClient`; OpenRouter e il default, Cerebras e supportato come alternativa e il mock e usato nei test.
- L'assistente prodotti e read-only nell'MVP e non aggiunge articoli al carrello ne crea ordini.
- La personalizzazione basata su visualizzazioni rispetta consenso e retention configurabili; gli ultimi acquisti derivano dalla storia ordini autorizzata.
- GDPR, Direttiva Omnibus e PCI-DSS sono requisiti di progetto, ma la conformita finale richiede verifica legale e assessment formale.
