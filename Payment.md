Use to create payments 

# Example 

```jsx
<Payment application="smsalert">
  {
    <PayBoxForm
      credits={creditsPerMonth}
      current={formValues}
    />
  }
</Payment>
```jsx

Notes: 
1. It accepts only one child
2. It inserts the following props into its children:
2.1. `companyID` - number
2.2 createPayment - function to call to create the payment request
2.3 payUsingBankTransfer 

```jsx
type Options = Immutable.Map({
  ...any other data
  companyID: number;
  amount: number;
})


type payUsingBankTransfer = (application: string, options : Options) => () => void;
```

# Example `payUsingBankTransfer`

```jsx

<button
  className="btn btn-text text-muted curson-pointer m-0 p-0"
  disabled={submitting}
  onClick={payUsingBankTransfer(
    "smsalert",
    Immutable.Map({
      Credits,
      companyID,
      amount,
    }),
  )}
  type="button">
  {"Plătesc prin transfer bancar"}
</button>
```