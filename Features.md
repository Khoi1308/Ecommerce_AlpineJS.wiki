# Voucher
## Admin
1. **Basic**
- Create new voucher: Configure parameters such as voucher code, discount type, value, and applicable conditions
- Update voucher: Edit information, extend validity period, or adjust quantity
- Activate / Deactivate voucher: Enable or disable vouchers without deleting them
- Delete voucher: perform soft delete or hard delete as needed
- View voucher list: Filter by status, campaign, or time period
2. **Advanced**
- Create vouchers by campaign: Generate multiple vouchers under a single marketing campaign
- Set complex conditions: Apply vouchers to specific categories, products, or target customers
- Voucher performance analytics: Track usage count, generated revenue, and conversion rate
## Customer
1. **Basic**
- View available vouchers: Display vouchers that the customer can currently use
- Apply voucher to order: Enter the voucher code or select from a list
- Validate voucher: Check voucher validity before applying
- View saved vouchers: Save favorite vouchers for future use
2. **Advanced**
- Suggest optimal voucher: Automatically recommend the voucher that offers the highest savings
- Stack vouchers: Combine multiple vouchers (if is_stackable = true)
- Claim/Use vouchers

# Promotion
## Admin
- CRUD promotion
- Apply/Remove promotions to products/categories
- Active/Deactive promotions
- Analytics & reports
- Cronjob (auto expire, price updates - coming soon)
## Public
- Get active promotions
- Get promotions by category
- Get promotions by product
- Get featured promotions