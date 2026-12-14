# Toolshop v3.0 — QA Portfolio

Independent QA practice project focused on manual web testing and API testing of Toolshop, a demo online store for tools and equipment.

## Project Information

- Application: [Toolshop v3.0](https://v3.practicesoftwaretesting.com/)
- Test basis: [Official documentation](https://testsmith-io.github.io/practice-software-testing/#/), Sprints 1–3
- Platform: Desktop
- OS: macOS Sonoma 14.2
- Browser: Google Chrome
- Project status: Completed

## Testing Scope

- Product catalog: search, filtering, sorting and pagination
- Product details and quantity selection
- Shopping cart and price calculations
- Checkout and payment
- Tool rentals
- Contact form
- REST API testing

## Testing Activities

- Requirements analysis
- Smoke testing
- Functional testing
- Positive and negative testing
- Equivalence partitioning
- Boundary value analysis
- Decision table testing
- State transition testing
- Bug reporting
- API testing with JavaScript assertions

## Manual Testing

| Metric | Result |
| --- | ---: |
| Test cases executed | 26 |
| Passed | 20 |
| Failed | 6 |
| Pass rate | 76.92% |
| Defects reported | 6 |

### Documentation

- [Test Plan](manual-testing/test-plan.md)
- [Smoke Checklist](manual-testing/smoke-checklist.md)
- [Test Design](manual-testing/test-design.md)
- [Test Run Report — PDF](manual-testing/test-run-report.pdf)
- [Test Run Results — CSV](manual-testing/test-run-results.csv)
- [Test Summary Report](manual-testing/test-summary-report.md)

## API Testing

API testing was performed in Postman using GET and POST requests.

Checks included HTTP status codes, response structure, data types, search, filtering, sorting, pagination and payment validation.

| Metric | Result |
| --- | ---: |
| API requests | 11 |
| Automated checks | 43 |
| Passed | 42 |
| Failed | 1 |
| Pass rate | 97.67% |
| Potential defects | 1 |

### Documentation

- [Postman Collection](api-testing/toolshop.postman_collection.json)
- [API Bug Report](api-testing/api-bug-report.md)
- [API Run Results](api-testing/api-run-results.png)
- [Failed API Test](api-testing/api-failed-test.png)

### How to Run API Tests

1. Download the Postman collection.
2. Import the collection into Postman.
3. Check the baseUrl collection variable.
4. Run the collection using Collection Runner.

One test may fail due to a potential payment validation defect described in the API Bug Report.

## Tools

- Qase
- Postman
- Swagger
- Chrome DevTools
- JavaScript
- GitHub
- Markdown

## About This Project

This is an independent QA portfolio project created for practical learning purposes. It is not commercial work or an official Toolshop project.
