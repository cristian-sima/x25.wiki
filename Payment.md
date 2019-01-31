Use to create payments 

# Example 

```jsx
<Payment application="smsalert">
  <PayBoxForm
    credits={creditsPerMonth}
    current={formValues}
  />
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

# Full example

```jsx

<Payment application="smsalert">
  <PayBoxForm
    credits={creditsPerMonth}
    current={formValues}
  />
</Payment>
```

and the file for `PayBoxForm`:

```jsx
// @flow
/* eslint-disable no-magic-numbers*/

import { getPrice } from "../util";

import React from "react";
import Big from "big.js";
import { Field } from "redux-form/immutable";

import { LoadingMessage } from "x25/Messages";
import { CustomSelect } from "x25/Inputs";
import { plainNumberToLocale } from "x25/utility";

import * as Immutable from "immutable";

const createOption = (text, months, credits) => {
  const creditsPerMonth = (
    new Big(months).
      times(new Big(credits))
  );

  return {
    name  : `${text} - ${creditsPerMonth} credite`,
    value : creditsPerMonth,
  };
};

const selectOptions = (credits) => ([
  createOption("1 lună", 1, credits),
  createOption("3 luni", 3, credits),
  createOption("6 luni", 6, credits),
  createOption("1 an", 12, credits),
  createOption("2 ani", 24, credits),
]);

type PayBoxPropTypes = {
  current: any;
  error?: any;
  submitting: bool;
  credits: string;
  payUsingBankTransfer: () => void;
};

class PayBox extends React.Component<PayBoxPropTypes> {
  props: PayBoxPropTypes;


  shouldComponentUpdate () {
    return true;
  }

  render () {
    const { current, companyID, error, submitting, credits, payUsingBankTransfer } = this.props;

    if (!current) {
      return null;
    }

    const
      Credits = current.get("Credits");

    const
      amount = getPrice(Credits);

    return (
      <form
        onSubmit={this.props.handleSubmit(this.props.createPayment)}>
        {error ? (
          <div className="alert alert-danger">
            {error}
          </div>
        ) : null}
        <div className="container">
          <div className="row">
            <div className="col">
              <div className="card mb-2 mt-2 shadow-sm">
                <div className="card-header">
                  <h5 className="my-0 font-weight-normal">{"SMS Alert"}</h5>
                </div>
                <div className="card-body">
                  <Field
                    component={CustomSelect}
                    data={selectOptions(credits)}
                    disable={submitting}
                    label="Durată"
                    name="Credits"
                  />
                  <h1 className="card-title pricing-card-title">
                    {`${plainNumberToLocale(amount)} lei`}
                  </h1>
                  <ul className="list-unstyled mt-3 mb-4">
                    <li>{"Scapă de grija informarii manuale"}</li>
                    <li>{"Oferă profesionalism clienților tăi"}</li>
                    <li>{"Atrage mai mulți clienți"}</li>
                  </ul>
                  {
                    submitting ? (
                      <LoadingMessage sm />
                    ) : (
                      <button
                        aria-label="Trimite"
                        className="btn btn-lg btn-block btn-primary"
                        disabled={submitting}
                        type="submit">
                        <i className="fa fa-credit-card mr-1" />
                        {"Achiziționez online"}
                      </button>
                    )
                  }
                  <hr />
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
                </div>
              </div>
            </div>
          </div>
        </div>
      </form>
    );
  }
}

export default PayBox;

```