**CanCheck** is a browser extension used to verify Internet Computer Smart Contracts metadata (Canisters)
for safer user experience during Internet Computer DApps usage

## Project Architecture Overview

Browser extension is based on manifest v3. Two main parts are:
* background script which has redux store and background tasks (daemon network requests listeners and browser api method executors )
* front end part which consists of popups rendered by React. 
Front end provides user experience and executes Dfinity Agent-Js method calls to IC canisters (DAB and Cover smart contracts)

![Scheme](images/architecture.jpg)



