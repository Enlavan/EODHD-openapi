# EODHD Financial Data API - OpenAPI Specification

Comprehensive OpenAPI 3.1.0 specification for the [EOD Historical Data (EODHD)](https://eodhd.com) Financial Data API.

## Overview

This repository contains a complete, modular OpenAPI specification for the EODHD API, which provides access to:

- **End-of-Day (EOD) Data**: Historical and current stock prices
- **Intraday & Real-time Data**: Live market data and ticks
- **Fundamentals**: Company financial statements, valuations, and metrics
- **Calendar Events**: Earnings, IPOs, splits, and trends
- **Economic Data**: Macro indicators and economic events
- **Options Data**: Options contracts and pricing
- **News & Sentiment**: Financial news and sentiment analysis
- **Technical Indicators**: Technical analysis data
- **Exchange Information**: Exchange details and symbol listings
- **Corporate Actions**: Dividends, splits, symbol changes, and insider transactions
- **Screening Tools**: Stock screening and search functionality

## Specification Structure

The specification is organized into modular files for better maintainability:

```
eodhd_openapi/
├── openapi.yaml                    # Main OpenAPI specification file
├── paths/                          # Individual endpoint definitions
│   ├── calendar_earnings.yaml
│   ├── calendar_ipos.yaml
│   ├── eod_{ticker}.yaml
│   ├── fundamentals_{ticker}.yaml
│   └── ... (33 endpoint files total)
├── components/
│   ├── index.yaml                 # Components index with references
│   ├── securitySchemes.yaml       # API authentication schemes
│   ├── parameters/                # Reusable parameters
│   │   ├── ApiToken.yaml
│   │   ├── FmtCsvJson.yaml
│   │   ├── DateFrom.yaml
│   │   └── DateTo.yaml
│   ├── responses/                 # Common response definitions
│   │   ├── UnauthorizedHtml.yaml
│   │   ├── ForbiddenHtml.yaml
│   │   ├── NotFoundHtml.yaml
│   │   └── TooManyHtml.yaml
│   └── schemas/                   # Data model schemas (58 files)
│       ├── Error.yaml
│       ├── InternalUser.yaml
│       └── ...
└── README.md                       # This file
```

## API Endpoints

The specification includes 33 API endpoints organized by category:

### Calendar Events
- `GET /calendar/earnings` - Upcoming and historical earnings
- `GET /calendar/ipos` - IPO calendar
- `GET /calendar/splits` - Stock splits calendar
- `GET /calendar/trends` - Market trends calendar

### End-of-Day Data
- `GET /eod/{ticker}` - Historical EOD prices
- `GET /eod-bulk-last-day/{exchange}` - Bulk EOD data for entire exchange
- `GET /historical-market-cap/{ticker}` - Historical market capitalization

### Intraday & Real-time
- `GET /intraday/{ticker}` - Intraday price data
- `GET /real-time/{ticker}` - Real-time quotes
- `GET /ticks` - Tick-level data

### Fundamentals
- `GET /fundamentals/{ticker}` - Comprehensive fundamental data

### Exchanges
- `GET /exchanges-list` - List all exchanges
- `GET /exchange-details/{EXCHANGE_CODE}` - Exchange details
- `GET /exchange-symbol-list/{exchangeCode}` - Symbols for exchange

### Economic Data
- `GET /economic-events` - Economic calendar events
- `GET /macro-indicator/{country}` - Macro economic indicators

### Options Data
- `GET /mp/unicornbay/options/contracts` - Options contracts
- `GET /mp/unicornbay/options/eod` - Options EOD data
- `GET /mp/unicornbay/options/underlying-symbols` - Underlying symbols

### News & Sentiment
- `GET /news` - Financial news
- `GET /sentiments` - Sentiment analysis
- `GET /news-word-weights` - News word weights analysis

### Technical Analysis
- `GET /technical/{ticker}` - Technical indicators

### Screening & Search
- `GET /screener` - Stock screener
- `GET /search/{query}` - Symbol search

### Dividends & Splits
- `GET /div/{ticker}` - Dividend history
- `GET /splits/{ticker}` - Split history

### Corporate Actions
- `GET /symbol-change-history` - Symbol changes
- `GET /insider-transactions` - Insider trading data

### Other
- `GET /logo/{symbol}` - Company logos
- `GET /internal-user` - User account information
- `GET /mp/unicornbay/spglobal/comp/{symbol}` - S&P Global company data
- `GET /mp/unicornbay/spglobal/list` - S&P Global company list

## Authentication

The API uses API key authentication via query parameter:

```
?api_token=YOUR_API_TOKEN
```

All endpoints require a valid API token. You can obtain one by registering at [eodhd.com](https://eodhd.com).

## Servers

Two API servers are available:

- **Primary**: `https://eodhd.com/api`
- **Alternative**: `https://eodhistoricaldata.com/api`

## Response Formats

Most endpoints support multiple output formats:

- **JSON** (default): Structured JSON response
- **CSV**: Comma-separated values
- **XML**: XML format (selected endpoints)

Specify format using the `fmt` query parameter:
```
?fmt=json
?fmt=csv
?fmt=xml
```

## Rate Limiting

The API implements rate limiting. When exceeded, responses include:

- **Status**: `429 Too Many Requests`
- **Headers**:
  - `X-RateLimit-Limit`: Requests per minute limit
  - `X-RateLimit-Remaining`: Requests remaining
  - `Retry-After`: Seconds to wait before retry

## Error Responses

Standard HTTP error codes are used:

- `400` - Bad Request: Invalid parameters
- `401` - Unauthorized: Invalid or missing API token
- `403` - Forbidden: Access denied for current subscription
- `404` - Not Found: Resource not found
- `429` - Too Many Requests: Rate limit exceeded
- `500` - Internal Server Error: Server error

Error responses include:
```json
{
  "status": 400,
  "error": "Bad Request",
  "message": "Detailed error message"
}
```

## Usage Examples

### Get EOD Data for Apple Stock
```bash
curl "https://eodhd.com/api/eod/AAPL.US?api_token=YOUR_TOKEN&fmt=json"
```

### Get Upcoming Earnings
```bash
curl "https://eodhd.com/api/calendar/earnings?api_token=YOUR_TOKEN&from=2024-01-01&to=2024-01-31&fmt=json"
```

### Get Real-time Quote
```bash
curl "https://eodhd.com/api/real-time/MSFT.US?api_token=YOUR_TOKEN&fmt=json"
```

### Get Fundamental Data
```bash
curl "https://eodhd.com/api/fundamentals/GOOGL.US?api_token=YOUR_TOKEN"
```

### Search for Symbols
```bash
curl "https://eodhd.com/api/search/Tesla?api_token=YOUR_TOKEN"
```

## OpenAPI Specification Compliance

This specification adheres to:

- **OpenAPI Specification 3.1.0**: [spec.openapis.org/oas/v3.1.0](https://spec.openapis.org/oas/v3.1.0.html)
- **JSON Schema 2020-12**: Full compatibility with modern JSON Schema
- **Swagger/OpenAPI**: Compatible with Swagger UI and other OpenAPI tools

## Viewing the Specification

### Using Swagger UI

1. Visit [Swagger Editor](https://editor.swagger.io/)
2. Load the `openapi.yaml` file
3. Explore the API interactively

### Using Redoc

```bash
npx @redocly/cli preview-docs openapi.yaml
```

### Using VS Code

Install the "OpenAPI (Swagger) Editor" extension and open `openapi.yaml`.

## Code Generation

Generate client libraries using OpenAPI Generator:

### Python Client
```bash
openapi-generator-cli generate -i openapi.yaml -g python -o ./python-client
```

### JavaScript/TypeScript Client
```bash
openapi-generator-cli generate -i openapi.yaml -g typescript-axios -o ./typescript-client
```

### Java Client
```bash
openapi-generator-cli generate -i openapi.yaml -g java -o ./java-client
```

### Other Languages
OpenAPI Generator supports 50+ languages. See: [openapi-generator.tech](https://openapi-generator.tech)

## Validation

Validate the specification:

```bash
# Using Redocly CLI
npx @redocly/cli lint openapi.yaml

# Using Swagger CLI
swagger-cli validate openapi.yaml

# Using OpenAPI CLI
openapi lint openapi.yaml
```

## Development

### Regenerating the Specification

The specification was generated from source JSON files using the included Python script:

```bash
python3 generate_specs.py
```

**Requirements**:
- Python 3.7+
- PyYAML: `pip install pyyaml`

### Modifying Endpoints

Each endpoint is in a separate file under `paths/`. Modify the relevant file and they will be automatically included via the references in `openapi.yaml`.

### Adding New Schemas

Add new schema files to `components/schemas/` and reference them in `components/index.yaml`.

## Resources

- **EODHD Website**: [eodhd.com](https://eodhd.com)
- **API Documentation**: [eodhd.com/financial-apis/](https://eodhd.com/financial-apis/)
- **API Registration**: [eodhd.com/register](https://eodhd.com/register)
- **Support**: support@eodhd.com

## Specification Version

- **Version**: 1.0.0
- **OpenAPI**: 3.1.0
- **Last Updated**: 2026-02-10

## License

This OpenAPI specification is provided as-is for use with the EODHD API. The API itself is proprietary and subject to EODHD's terms of service.

## Contributing

To contribute to this specification:

1. Fork the repository
2. Create a feature branch
3. Make your changes to the relevant files
4. Validate the specification
5. Submit a pull request

## Tags

`openapi` `api` `financial-data` `stocks` `market-data` `eodhd` `swagger` `rest-api` `trading` `finance`

## Changelog

### 1.0.0 (2026-02-10)
- Initial release
- Complete specification for all 33 EODHD API endpoints
- Modular structure with separate files per endpoint
- 58 schema definitions
- Comprehensive documentation and examples
