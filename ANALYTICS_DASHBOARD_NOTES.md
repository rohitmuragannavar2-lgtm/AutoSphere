# AutoSphere Admin Analytics

The Admin dashboard Overview now includes three live analytics charts:

1. **Service requests by status** — bar chart calculated from the service requests returned by the existing admin API.
2. **Service status distribution** — doughnut chart using the same live request data.
3. **Monthly collected revenue** — line chart calculated from recorded invoice payments returned by `/api/admin/billing/invoices`.

The charts use Recharts. From the `frontend` directory run:

```bash
npm install
npm run build
```

The revenue chart uses `amount_paid` / `amountPaid` and the invoice paid/updated/created date fields. If the backend returns no invoice data, it displays zero revenue rather than fabricated figures. All chart values are derived from API responses; no demo numbers are embedded.
