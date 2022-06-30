## **Description** 

add bid action

## **Actors** 

Subscribed user .
store owners and managers with bids permission

## **Pre conditions** 

User is logged in and had a bid on an existing product. 

## **Parameters** 

store identifier, customer name, bid price, item identifier, amount

## **Post conditions** 

The legal action was successfully performed in the store for the given item
and in the costumer's cart.

## **Sequence of events**
1. The user is a subscribed user.

2. The item it tries to bid is an item that exists in the store.

3. The bid is added to the store.

4. the user modifies the bud's price. 

5. the price of the bid updated and all owners and relevant manages get a notification and need to approve agene.

