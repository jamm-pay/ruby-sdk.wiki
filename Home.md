# Version 1.7.0

## New Features

On Session Payment now supports one-time payment mode.

```ruby
Jamm::Payment.on_session(
    one_time: true,                     👈️👈️👈️
    buyer: Jamm::OpenAPI::Buyer.new(
        email: 'foo@example.com',
        name: 'Yamada Taro',
        force_kyc: true,
        katakana_last_name: 'ヤマダ',
        katakana_first_name: 'タロウ',
        address: 'Tokyo, Minato-ku 1-2-3',
        birth_date: '2000-01-23',
        gender: 'male',
        metadata: {},
    ),
    charge: Jamm::OpenAPI::InitialCharge.new(
        price: 1000,
        description: 'Test payment',
        metadata: {},
    ),
    redirect: Jamm::OpenAPI::URL.new(
        success_url: 'https://jamm-pay.jp/success',
        failure_url: 'https://jamm-pay.jp/fail',
    )
)
```

# Version 1.6.0

## Improvements

`customer.update()` methods now supports updating customer (buyer) email and phone number.

```ruby
Jamm::Customer.update('cus-12345', {
    email: 'new-email-address@example.com',
    phone: '09012345678',
})
```

Please check out [Customer Update Parameters](https://github.com/jamm-pay/ruby-sdk/blob/main/lib/jamm/api/models/customer_service_update_customer_body.rb#L41-L54
) for more information.

# Version 1.5.0

## New Features

Added a new `link_initiated` field to the `Jamm::Customer.get` response that indicates whether a payment link associated with this customer has been clicked or initialized.

Please check [Customer](https://github.com/jamm-pay/ruby-sdk/blob/main/lib/jamm/api/models/v1_customer.rb#L36-L47) object for more information.

## Minor Changes

### Optional Redirect Links

Redirect links are now optional. If a redirect link is provided, the user will be redirected, otherwise they will remain on the same page.

```ruby
# On Session Payment with redirect object.
Jamm::Payment.on_session(
    buyer: Jamm::OpenAPI::Buyer.new(
        email: 'foo@example.com',
        name: 'Yamada Taro',
        force_kyc: true,
        katakana_last_name: 'ヤマダ',
        katakana_first_name: 'タロウ',
        address: 'Tokyo, Minato-ku 1-2-3',
        birth_date: '2000-01-23',
        gender: 'male',
        metadata: {},
    ),
    charge: Jamm::OpenAPI::InitialCharge.new(
        price: 1000,
        description: 'Test payment',
        metadata: {},
    ),
    # Only set this object when merchant wants to redirect
    # user back after completing payment approval.
    redirect: Jamm::OpenAPI::URL.new(               👈️👈️👈️
        success_url: 'https://jamm-pay.jp/success',
        failure_url: 'https://jamm-pay.jp/fail',
    )
)

# On Session Payment without redirect object.
Jamm::Payment.on_session(
    buyer: Jamm::OpenAPI::Buyer.new(
        email: 'foo@example.com',
        name: 'Yamada Taro',
        force_kyc: true,
        katakana_last_name: 'ヤマダ',
        katakana_first_name: 'タロウ',
        address: 'Tokyo, Minato-ku 1-2-3',
        birth_date: '2000-01-23',
        gender: 'male',
        metadata: {},
    ),
    charge: Jamm::OpenAPI::InitialCharge.new(
        price: 1000,
        description: 'Test payment',
        metadata: {},
    ),
    # Omit redirect object when merchant does not need to
    # bring user back to website after payment approval.
)
```

# Version 1.4.0

We are deprecating some methods from older versions.
You will see deprecation warning when those methods are called, and we will remove them entirely from our backend in future versions.
Once it's removed from our backend, all method calls will return HTTP error.

Please follow our migration guide in below to transition to our latest methods.

## Deprecating Methods

- Jamm::Charge::create_with_redirect
- Jamm::Charge::create_without_redirect
- Jamm::Charge::get
- Jamm::Charge::list

## Migration Guide

### Jamm::Charge::create_with_redirect

This method was supposed to provide Payment Link to bring customer to Jamm application to confirm and approve their payment.
Ruby SDK 1.4.0 start to provide such functionality through `Jamm::Payment.on_session` method.

If you are creating Payment Link for new customer, you should have `buyer` object attached.
The input structure is exactly the same, just swap the method call.

```ruby
# DEPRECATING
Jamm::Charge.create_with_redirect(
    buyer: Jamm::OpenAPI::Buyer.new(
        email: 'foo@example.com',
        name: 'Yamada Taro',
        force_kyc: true,
        katakana_last_name: 'ヤマダ',
        katakana_first_name: 'タロウ',
        address: 'Tokyo, Minato-ku 1-2-3',
        birth_date: '2000-01-23',
        gender: 'male',
        metadata: {},
    ),
    charge: Jamm::OpenAPI::InitialCharge.new(
        price: 1000,
        description: 'Test payment',
        metadata: {},
    ),
    redirect: Jamm::OpenAPI::URL.new(
        success_url: 'https://jamm-pay.jp/success',
        failure_url: 'https://jamm-pay.jp/fail'
    )
)

# NEW
Jamm::Payment.on_session(               👈️👈️👈️
    buyer: Jamm::OpenAPI::Buyer.new(
        email: 'foo@example.com',
        name: 'Yamada Taro',
        force_kyc: true,
        katakana_last_name: 'ヤマダ',
        katakana_first_name: 'タロウ',
        address: 'Tokyo, Minato-ku 1-2-3',
        birth_date: '2000-01-23',
        gender: 'male',
        metadata: {},
    ),
    charge: Jamm::OpenAPI::InitialCharge.new(
        price: 1000,
        description: 'Test payment',
        metadata: {},
    ),
    redirect: Jamm::OpenAPI::URL.new(
        success_url: 'https://jamm-pay.jp/success',
        failure_url: 'https://jamm-pay.jp/fail',
    )
)
```

If you are creating Payment Link for the existing customer, you should have `customer` object attached.
The input structure is exactly the same, just swap the method call.

```ruby
# DEPRECATING
Jamm::Charge.create_with_redirect(
    customer: 'cus-12345',
    charge: Jamm::OpenAPI::InitialCharge.new(
        price: 1000,
        description: 'Test payment',
        metadata: {},
    ),
    redirect: Jamm::OpenAPI::URL.new(
        success_url: 'https://jamm-pay.jp/success',
        failure_url: 'https://jamm-pay.jp/fail',
    )
)

# NEW
Jamm::Payment.on_session(               👈️👈️👈️
    customer: 'cus-12345',
    charge: Jamm::OpenAPI::InitialCharge.new(
        price: 1000,
        description: 'Test payment',
        metadata: {},
    ),
    redirect: Jamm::OpenAPI::URL.new(
        success_url: 'https://jamm-pay.jp/success',
        failure_url: 'https://jamm-pay.jp/fail'
    )
)
```

### Jamm::Charge::create_without_redirect

This method was supposed to immediately withdraw money from the existing customer's bank account.

Ruby SDK 1.4.0 start to provide such functionality through `Jamm::Payment.off_session` method.

```ruby
# DEPRECATING
Jamm::Charge.create_without_redirect(
    customer: 'cus-12345',
    charge: Jamm::OpenAPI::InitialCharge.new(
        price: 1000,
        description: 'Test payment',
        metadata: {},
    )
)

# NEW
Jamm::Payment.off_session(               👈️👈️👈️
    customer: 'cus-12345',
    charge: Jamm::OpenAPI::InitialCharge.new(
        price: 1000,
        description: 'Test payment',
        metadata: {},
    )
)
```

### Jamm::Charge::get

```ruby
# DEPRECATING
Jamm::Charge.get('chg-12345')

# NEW
Jamm::Payment.get('chg-12345')           👈️👈️👈️
```

### Jamm::Charge::list

```ruby
# DEPRECATING
Jamm::Charge.list(
  customer: 'cus-12345',
)

# NEW
Jamm::Payment.list(                       👈️👈️👈️
  customer: 'cus-12345',
)
```