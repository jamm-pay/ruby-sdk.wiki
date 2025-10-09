# Minor Changes

## Version 1.5.0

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
        metadata: {}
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
        failure_url: 'https://jamm-pay.jp/fail'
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
        metadata: {}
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

## Older Releases

Please refer to our [CHANGELOG](https://github.com/jamm-pay/ruby-sdk/wiki/CHANGELOG).