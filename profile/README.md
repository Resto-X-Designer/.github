## System Architecture

### Core Platforms

#### Order Manager System (OMS)
**Tech Stack:** C# ASP.NET MVC  
The central hub for order management and fulfillment operations.

- T6ordermanager.com web application
- Custom ShipStation integration library
- API endpoints for ecommerce and external order creation
- Primary system for order tracking and fulfillment coordination

#### Customer Portal API
**Tech Stack:** C# ASP.NET WebAPI  
Backend API powering customer-facing functionality.

- Customer onboarding and account management
- Order viewing, editing, and approval workflows
- Payment processing and payment center
- Ecommerce platform integrations
- Product designer backend services
- Product catalog management
- Manual order creation tools

**Branches:**
- `master`: Core API functionality (Azure Web Service)
- `JM/KonvaMasterMergeV3`: Product Designer thumbnail and base file generation (Azure VM)

#### Customer Portal Frontend
**Tech Stack:** React  
User interface for customer interactions.

- Dashboard and analytics
- Manual order entry
- Pending order approval/denial
- Product catalog browsing
- Interactive product designer
- Payment center
- New customer onboarding flows

### APIs

#### Through6 API v2
**Tech Stack:** C# ASP.NET WebAPI  
External API for partner integrations.

- Order creation and viewing
- Product listing and details
- Style listing and details
- *Note: Shopping cart functionality deprecated*

### Automation Services

#### OMS Services Collection
**Tech Stack:** C# WPF  
Suite of automated order processing tools.

- Automatic order approval
- Order issue detection and checking
- Flat rate shipping automation
- Product copy and move operations
- Due date updates and management

#### Pre-Check Service
**Tech Stack:** C# WPF  
Order pre-processing and validation.

- Due date assignment
- Facility assignment
- Custom processing detection
- Bulk order determination
- Automated production release when criteria met

#### Auto Panel Service
**Tech Stack:** C# WPF  
Automated art file paneling system (see IT: 11.10).

**Branches:**
- `master`: Handles files from Through6 Product Designer and Base File Upload
- `teespring`: On-demand paneling for API orders (creates only specified sizes)

#### Print Services Collection
**Tech Stack:** C# WPF  
Printing and art file automation tools.

- **ProcessRoll**: Automatically populates roll files with art from library/URLs, adds operator spacers, generates roll summary PDFs
- **PrintRollHotFolder**: Moves roll files to printer/RIP hot folders via OMS control

#### DTG Print Service
**Tech Stack:** C# WPF  
Direct-to-garment printing automation.

- Monitors `DTGProcessPrints` database table
- Downloads DTG art files from Dropbox
- Delivers files to Kornit printers

### Financial Services

#### Invoice Sync Service
**Tech Stack:** C# WPF  
QuickBooks Online integration.

- Syncs invoices to QuickBooks based on `InvoiceProcessor` table
- Emails invoices for termed accounts
- Marks invoices for Stripe charging for credit accounts

#### Stripe Payment Service
**Tech Stack:** C# WPF  
Payment processing automation.

- Processes Stripe payments from `InvoiceProcessor` table
- Creates QuickBooks payment records
- Fallback logic for missed/lost QuickBooks webhooks

#### Collections Service
**Tech Stack:** C# WPF  
Account management for overdue payments.

- Marks invoices as overdue
- Freezes customer accounts and items
- Sends suspension notification emails

#### Invoice Reminder Service
**Tech Stack:** C# WPF  
Payment reminder automation.

- Identifies NET termed invoices due today
- Sends automated reminder emails

#### Product Sharing Reports
**Tech Stack:** C# WPF  
Monthly reporting automation.

- Generates product sharing reports
- Distributes to origins and sellers monthly

### Microservices

#### Product Designer Lambda Services
**Tech Stack:** C# AWS Lambda  
Cloud-based image processing and base file generation.

**Active Production Services:**
- `AWSLambda_ProductDesigner_SinglePanel`
- `AWSLambda_ProductDesigner_StandardBase`
- `AWSLambda_ProductDesigner_SublimationBase`
- `AWSLambda_ProductDesigner_DTGCreatorFix`
- `AWSLambda_ProductDesigner_MultiBaseGeneratorV2Fix`
- `AWSLambda_MarcoPrintFrameCrop`

Handles specialized cropping and formatting for DTG and Marco framed prints.

## Technology Summary

- **Backend:** C# ASP.NET MVC/WebAPI, C# WPF Services
- **Frontend:** React
- **Cloud:** AWS Lambda, Azure Web Services, Azure VM
- **Integrations:** ShipStation, QuickBooks Online, Stripe, Dropbox
- **Printing:** Kornit DTG Printers

## Development Notes

- Most repositories contain deprecated code/folders - refer to individual repo documentation for active components
- Services are designed to work together as a cohesive ecosystem
- Database tables drive many automation workflows (`DTGProcessPrints`, `InvoiceProcessor`, etc.)
- The system supports both manual and automated workflows throughout the order lifecycle

## Contact

For questions about specific repositories or systems, contact the Resto Athletic USA development team.
