Contains all information about the current company.

The module `x25/Company` has: 
- `<LoadCompany appName="auto" />`
- `companySelectors` 
- `companyReducer`

# LoadCompany

It loads the company. The `appName` is the application for which is done the init-session

Example:
```jsx

import { LoadCompany } from "x25/Company";

<LoadCompany appName="auto">
 <div />
</LoadCompany>
```

It does not display `<div />` until the company is loaded


# companySelectors


```jsx
export const selectors = {
  getCurrentCompany,
  getCurrentCompanyIsFetched,
  getCurrentCompanyIsFetching,
  getCurrentCompanyHasError,
  getCurrentCompanyShouldFetch,
  getCompanyModules,
};

```