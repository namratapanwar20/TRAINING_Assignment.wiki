#  ACTIVITY - 1.

    Order Id: HWMDEMO1000 
    Order Status: Created 
    Order Items: any two products from catalog. 
    Order Items Status: Created
    Customer Name: Mark Tailor 
    Shipping Address: 
    HotWax Media Inc. 
    136 S MAIN ST #A200 
    Salt Lake City, UT, USA 
    Zip: 84101 
    Phone: 877.736.4080 
    Email Address: mark.tailor@hotwaxmedia.com 
    Shipping Method: UPS Ground 
    Billing Method: Credit Card - Visa 4111 1111 1111 1111 
    Billing Address:  
    HotWax Media Inc.
    136 S MAIN ST #A200 
    Salt Lake City, UT, USA 
    Zip: 84101 
    Phone: 877.736.4080 
----
```xml
<?xml version="1.0" encoding="UTF-8"?>

<entity-engine-xml>

//PARTY - PERSON  

<Party createdByUserLogin="admin" createdDate="2024-01-23 14:12:51.276" partyId="10000" partyTypeId="PERSON" preferredCurrencyUomId="USD" statusId="PARTY_ENABLED"/> 
<Person firstName="Mark" lastName="Tailor" lastUpdatedStamp="2024-01-23 14:12:51.332" lastUpdatedTxStamp="2024-01-23 14:12:51.275" partyId="10000"/>
<UserLogin currentPassword="1234" partyId="10000" passwordHint="1234" requirePasswordChange="N" userLoginId="Mark_Tailor"/>
<PartyAndUserLogin currentPassword="ofbiz" partyId="10000" partyTypeId="PERSON" passwordHint="1234" userLoginId="Mark_Tailor"/> 

//ORDER and ORDERITEM

<OrderHeader createdBy="Mark_Tailor" currencyUom="USD" entryDate="2024-02-06 14:17:04.0" grandTotal="40.00" orderDate="2024-02-06 14:16:48.0" orderId="HWMDEMO1001" orderName="PENCIL" orderTypeId="SALES_ORDER" priority="2" productStoreId="9000" salesChannelEnumId="WEB_SALES_CHANNEL" statusId="ORDER_CREATED"/> 
<OrderItem  orderId="HWMDEMO1001" orderItemSeqId="ord1" orderItemTypeId="PRODUCT_ORDER_ITEM" productCategoryId="101" productId="GZ-2644" quantity="3.000000" statusId="ITEM_CREATED" unitPrice="4.000"/> 
<OrderItem orderId="HWMDEMO1001" orderItemSeqId="ord2" orderItemTypeId="PRODUCT_ORDER_ITEM" productCategoryId="102" productId="GZ-1004" quantity="3.000000" statusId="ITEM_CREATED" unitPrice="4.000"/> 

//PAYMENTPREFERENCE

<PaymentMethod  paymentMethodId="pay_1000" paymentMethodTypeId="CREDIT_CARD" partyId="10000"/>
<CreditCard paymentMethodId="pay_1000" cardType="CCT_VISA"  cardNumber="4111 1111 1111 1111"  suffixOnCard="Mr." validFromDate="1/2024" expireDate="4/2030" firstNameOnCard="Mark" lastNameOnCard="Tailor" />  
<OrderPaymentPreference createdByUserLogin="Mark_Tailor" createdDate="2024-02-06 12:17:13.529" orderId="HWMDEMO1001" orderPaymentPreferenceId="act_10002" paymentMethodId="pay_1000" paymentMethodTypeId="CREDIT_CARD" statusId="PAYMENT_AUTHORIZED"/>

//SHIPPING and BILLING LOCATION 

<ContactMech contactMechId="10000" contactMechTypeId="EMAIL_ADDRESS" infoString="mark.tailor@hotwaxmedia.com"/>
<ContactMech contactMechId="10001" contactMechTypeId="POSTAL_ADDRESS"/>
<ContactMech contactMechId="10002" contactMechTypeId="TELECOM_NUMBER"/>
<ContactMech contactMechId="10003" contactMechTypeId="POSTAL_ADDRESS"/>
<ContactMech contactMechId="10005" contactMechTypeId="TELECOM_NUMBER"/>

<PostalAddress address1="136 S MAIN ST" address2="Salt Lake City" attnName="HotWax Media Inc." city="UT" contactMechId="10001" countryGeoId="USA" postalCode="84101" toName="Mark Tailor"/> 

<PostalAddress address1="136 S MAIN ST" address2="Salt Lake City" attnName="HotWax Media Inc." city="UT" contactMechId="10003" countryGeoId="USA" postalCode="84101" toName="Mark Tailor"/> 

<TelecomNumber contactMechId="10002" contactNumber="877.736.4080" countryCode="11"/>
<TelecomNumber contactMechId="10005" contactNumber="877.736.4081" countryCode="13"/>

<OrderContactMech contactMechId="10000" contactMechPurposeTypeId="ORDER_EMAIL" orderId="HWMDEMO1001"/> 
<OrderContactMech contactMechId="10001" contactMechPurposeTypeId="SHIPPING_LOCATION" orderId="HWMDEMO1001"/> 
<OrderContactMech contactMechId="10002" contactMechPurposeTypeId="PHONE_BILLING" orderId="HWMDEMO1001"/> 
<OrderContactMech contactMechId="10003" contactMechPurposeTypeId="BILLING_LOCATION" orderId="HWMDEMO1001"/> 
<OrderContactMech contactMechId="10005" contactMechPurposeTypeId="PHONE_SHIPPING" orderId="HWMDEMO1001"/> 


// SHIPMENT_GROUP 

<OrderItemShipGroup carrierPartyId="UPS " carrierRoleTypeId="CARRIER" contactMechId="10001" orderId="HWMDEMO1001" shipGroupSeqId="0001" shipmentMethodTypeId="GROUND" telecomContactMechId="10002"/>

</entity-engine-xml>
```

![Screenshot from 2024-02-06 17-46-18](https://github.com/namratapanwar20/TRAINING_Assignment/assets/116093745/549637d7-83fb-47c4-b0a8-3503f2466fc2)

![Screenshot from 2024-02-06 17-46-37](https://github.com/namratapanwar20/TRAINING_Assignment/assets/116093745/1dc05b25-6ab4-4eb6-9943-d8f371869faf)

![Screenshot from 2024-02-06 17-47-21](https://github.com/namratapanwar20/TRAINING_Assignment/assets/116093745/659ed602-7068-464c-ae62-e6068fbc717e)

![Screenshot from 2024-02-06 17-47-36](https://github.com/namratapanwar20/TRAINING_Assignment/assets/116093745/c6548da5-2c9f-4258-a3ff-237f6a85fbb0)


#  ACTIVITY - 2.

    Order Id: HWMDEMO1001
    Order Status: Approved
    Order Items: any two products from catalog.
    Order Items Status: Approved
    Customer Name: Mark Tailor
    Shipping Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT,USA
    Zip: 84101
    Phone: 877.736.4080
    Email Address: mark.tailor@hotwaxmedia.com
    Shipping Method: UPS Ground
    Billing Method: Credit Card - Discover
    Billing Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT, USA
    Zip: 84101
    Phone: 877.736.4080
---
```xml
<?xml version="1.0" encoding="UTF-8"?>

<entity-engine-xml>

//PARTY - PERSON  

<Party createdByUserLogin="admin" createdDate="2024-01-23 14:12:51.276" partyId="10000" partyTypeId="PERSON" preferredCurrencyUomId="USD" statusId="PARTY_ENABLED"/> 
<Person firstName="Mark" lastName="Tailor" lastUpdatedStamp="2024-01-23 14:12:51.332" lastUpdatedTxStamp="2024-01-23 14:12:51.275" partyId="10000"/>
<UserLogin currentPassword="1234" partyId="10000" passwordHint="1234" requirePasswordChange="N" userLoginId="Mark_Tailor"/>
<PartyAndUserLogin currentPassword="ofbiz" partyId="10000" partyTypeId="PERSON" passwordHint="1234" userLoginId="Mark_Tailor"/> 

//ORDER and  ORDERITEM

<OrderHeader createdBy="Mark_Tailor" currencyUom="USD" entryDate="2024-02-06 14:17:04.0" grandTotal="40.00" orderDate="2024-02-06 14:16:48.0" orderId="HWMDEMO1001" orderName="PENCIL" orderTypeId="SALES_ORDER" priority="2" productStoreId="9000" salesChannelEnumId="WEB_SALES_CHANNEL" statusId="ORDER_APPPROVED"/> 
<OrderItem  orderId="HWMDEMO1001" orderItemSeqId="ord1" orderItemTypeId="PRODUCT_ORDER_ITEM" productCategoryId="101" productId="GZ-2644" quantity="3.000000" statusId="ITEM_CREATED" unitPrice="4.000"/> 
<OrderItem orderId="HWMDEMO1001" orderItemSeqId="ord2" orderItemTypeId="PRODUCT_ORDER_ITEM" productCategoryId="102" productId="GZ-1004" quantity="3.000000" statusId="ITEM_CREATED" unitPrice="4.000"/> 

//PAYMENTPREFERENCE

<PaymentMethod  paymentMethodId="pay_10002" paymentMethodTypeId="CREDIT_CARD" partyId="10000"/>
<CreditCard paymentMethodId="pay_10002" cardType="CCT_DISCOVER"  cardNumber="4111 1111 1111 1123"  suffixOnCard="Mr." validFromDate="1/2024" expireDate="4/2030" firstNameOnCard="Mark" lastNameOnCard="Tailor" />  
<OrderPaymentPreference createdByUserLogin="Mark_Tailor" createdDate="2024-02-06 12:17:13.529" orderId="HWMDEMO1001" orderPaymentPreferenceId="act_10002" paymentMethodId="pay_10002" paymentMethodTypeId="CREDIT_CARD" statusId="PAYMENT_AUTHORIZED"/>

//SHIPPING and BILLING LOCATION 

<ContactMech contactMechId="10000" contactMechTypeId="EMAIL_ADDRESS" infoString="mark.tailor@hotwaxmedia.com"/>
<ContactMech contactMechId="10001" contactMechTypeId="POSTAL_ADDRESS"/>
<ContactMech contactMechId="10002" contactMechTypeId="TELECOM_NUMBER"/>
<ContactMech contactMechId="10003" contactMechTypeId="POSTAL_ADDRESS"/>
<ContactMech contactMechId="10005" contactMechTypeId="TELECOM_NUMBER"/>

<PostalAddress address1="136 S MAIN ST" address2="Salt Lake City" attnName="HotWax Media Inc." city="UT" contactMechId="10001" countryGeoId="USA" postalCode="84101" toName="Mark Tailor"/> 

<PostalAddress address1="136 S MAIN ST" address2="Salt Lake City" attnName="HotWax Media Inc." city="UT" contactMechId="10003" countryGeoId="USA" postalCode="84101" toName="Mark Tailor"/> 

<TelecomNumber contactMechId="10002" contactNumber="877.736.4080" countryCode="11"/>
<TelecomNumber contactMechId="10005" contactNumber="877.736.4081" countryCode="13"/>

<OrderContactMech contactMechId="10000" contactMechPurposeTypeId="ORDER_EMAIL" orderId="HWMDEMO1001"/> 
<OrderContactMech contactMechId="10001" contactMechPurposeTypeId="SHIPPING_LOCATION" orderId="HWMDEMO1001"/> 
<OrderContactMech contactMechId="10002" contactMechPurposeTypeId="PHONE_BILLING" orderId="HWMDEMO1001"/> 
<OrderContactMech contactMechId="10003" contactMechPurposeTypeId="BILLING_LOCATION" orderId="HWMDEMO1001"/> 
<OrderContactMech contactMechId="10005" contactMechPurposeTypeId="PHONE_SHIPPING" orderId="HWMDEMO1001"/> 


// SHIPMENT_GROUP 

<OrderItemShipGroup carrierPartyId="UPS " carrierRoleTypeId="CARRIER" contactMechId="10001" orderId="HWMDEMO1001" shipGroupSeqId="0001" shipmentMethodTypeId="GROUND" telecomContactMechId="10002"/>

</entity-engine-xml>
```

![Screenshot from 2024-02-06 17-30-43](https://github.com/namratapanwar20/TRAINING_Assignment/assets/116093745/cbdcf9a3-ad7f-4085-accf-f4b2e186136b)


![Screenshot from 2024-02-06 17-31-01](https://github.com/namratapanwar20/TRAINING_Assignment/assets/116093745/0bcb72a8-ed0c-4427-9bee-f57e542b7ca6)


![Screenshot from 2024-02-06 17-32-41](https://github.com/namratapanwar20/TRAINING_Assignment/assets/116093745/5f54c5d0-e163-46db-a615-b07562d71ec2)

![Screenshot from 2024-02-06 17-32-59](https://github.com/namratapanwar20/TRAINING_Assignment/assets/116093745/89baab42-12d9-4972-9326-b191c713b7b1)




#  ACTIVITY - 3.

    Order Id: HWMDEMO1001
    Order Status: Cancelled
    Order Items: any two products from catalog.
    Order Items Status: Cancelled
    Customer Name: Mark Tailor
    Shipping Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT, USA
    Zip: 84101
    Phone: 877.736.4080
    Email Address: mark.tailor@hotwaxmedia.com
    Shipping Method: FEDEX Ground
    Billing Method: COD
    Billing Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT, USA
    Zip: 84101
    Phone: 877.736.4080
---
```xml
<?xml version="1.0" encoding="UTF-8"?>

<entity-engine-xml>

//PARTY - PERSON  

<Party createdByUserLogin="admin" createdDate="2024-01-23 14:12:51.276" partyId="10000" partyTypeId="PERSON" preferredCurrencyUomId="USD" statusId="PARTY_ENABLED"/> 
<Person firstName="Mark" lastName="Tailor" lastUpdatedStamp="2024-01-23 14:12:51.332" lastUpdatedTxStamp="2024-01-23 14:12:51.275" partyId="10000"/>
<UserLogin currentPassword="1234" partyId="10000" passwordHint="1234" requirePasswordChange="N" userLoginId="Mark_Tailor"/>
<PartyAndUserLogin currentPassword="ofbiz" partyId="10000" partyTypeId="PERSON" passwordHint="1234" userLoginId="Mark_Tailor"/> 

//ORDER and ORDERITEM

<OrderHeader createdBy="Mark_Tailor" currencyUom="USD" entryDate="2024-02-06 14:17:04.0" grandTotal="40.00" orderDate="2024-02-06 14:16:48.0" orderId="HWMDEMO1001" orderName="PENCIL" orderTypeId="SALES_ORDER" priority="2" productStoreId="9000" salesChannelEnumId="WEB_SALES_CHANNEL" statusId="ORDER_APPPROVED"/> 
<OrderItem  orderId="HWMDEMO1001" orderItemSeqId="ord1" orderItemTypeId="PRODUCT_ORDER_ITEM" productCategoryId="101" productId="GZ-2644" quantity="3.000000" statusId="ITEM_CREATED" unitPrice="4.000"/> 
<OrderItem orderId="HWMDEMO1001" orderItemSeqId="ord2" orderItemTypeId="PRODUCT_ORDER_ITEM" productCategoryId="102" productId="GZ-1004" quantity="3.000000" statusId="ITEM_CREATED" unitPrice="4.000"/> 

//PAYMENTPREFERENCE

<OrderPaymentPreference createdByUserLogin="Mark_Tailor" createdDate="2024-02-06 17:57:13.529" orderId="HWMDEMO1001" orderPaymentPreferenceId="act_10002" paymentMethodTypeId="EXT_COD" statusId="PAYMENT_AUTHORIZED"/>

//SHIPPING and BILLING LOCATION 

<ContactMech contactMechId="10000" contactMechTypeId="EMAIL_ADDRESS" infoString="mark.tailor@hotwaxmedia.com"/>
<ContactMech contactMechId="10001" contactMechTypeId="POSTAL_ADDRESS"/>
<ContactMech contactMechId="10002" contactMechTypeId="TELECOM_NUMBER"/>
<ContactMech contactMechId="10003" contactMechTypeId="POSTAL_ADDRESS"/>
<ContactMech contactMechId="10005" contactMechTypeId="TELECOM_NUMBER"/>

<PostalAddress address1="136 S MAIN ST" address2="Salt Lake City" attnName="HotWax Media Inc." city="UT" contactMechId="10001" countryGeoId="USA" postalCode="84101" toName="Mark Tailor"/> 

<PostalAddress address1="136 S MAIN ST" address2="Salt Lake City" attnName="HotWax Media Inc." city="UT" contactMechId="10003" countryGeoId="USA" postalCode="84101" toName="Mark Tailor"/> 

<TelecomNumber contactMechId="10002" contactNumber="877.736.4080" countryCode="11"/>
<TelecomNumber contactMechId="10005" contactNumber="877.736.4081" countryCode="13"/>

<OrderContactMech contactMechId="10000" contactMechPurposeTypeId="ORDER_EMAIL" orderId="HWMDEMO1001"/> 
<OrderContactMech contactMechId="10001" contactMechPurposeTypeId="SHIPPING_LOCATION" orderId="HWMDEMO1001"/> 
<OrderContactMech contactMechId="10002" contactMechPurposeTypeId="PHONE_BILLING" orderId="HWMDEMO1001"/> 
<OrderContactMech contactMechId="10003" contactMechPurposeTypeId="BILLING_LOCATION" orderId="HWMDEMO1001"/> 
<OrderContactMech contactMechId="10005" contactMechPurposeTypeId="PHONE_SHIPPING" orderId="HWMDEMO1001"/> 

// SHIPMENT_GROUP 

<OrderItemShipGroup carrierPartyId="FEDEX" carrierRoleTypeId="CARRIER" contactMechId="10001" orderId="HWMDEMO1001" shipGroupSeqId="0001" shipmentMethodTypeId="GROUND" telecomContactMechId="10002"/>

</entity-engine-xml>
```

![Screenshot from 2024-02-06 18-26-16](https://github.com/namratapanwar20/TRAINING_Assignment/assets/116093745/57183d09-abcf-4ed6-8cab-729566978a1f)

![Screenshot from 2024-02-06 18-26-31](https://github.com/namratapanwar20/TRAINING_Assignment/assets/116093745/b1336dbd-c401-4a79-9cd1-4b6695760c15)


![Screenshot from 2024-02-06 18-26-53](https://github.com/namratapanwar20/TRAINING_Assignment/assets/116093745/f0373761-9643-43ec-aaff-ec895a3363d5)

![Screenshot from 2024-02-06 18-27-07](https://github.com/namratapanwar20/TRAINING_Assignment/assets/116093745/66cd3484-894a-4ddb-a5fa-558255047f7b)

#  ACTIVITY - 4.

    Order Id: HWMDEMO1001
    Order Status: Completed
    Order Items: any two products from catalog.
    Order Items Status: Completed
    Customer Name: Mark Tailor
    Shipping Address:
    HotWax Media Inc.
    307 W 200 S
    Suite 4003
    Salt Lake City, UT
    Zip: 84101
    Phone: 888.405.2667
    Email Address: mark.tailor@hotwaxmedia.com
    Shipping Method: UPS Ground
    Billing Method: Credit Card - AMEX
    Billing Address:
    HotWax Media Inc.
    307 W 200 S
    Suite 4003
    Salt Lake City, UT
    Zip: 84101
    Phone: 888.405.2667
---
```xml
<?xml version="1.0" encoding="UTF-8"?>

<entity-engine-xml>

//PARTY - PERSON  

<Party createdByUserLogin="admin" createdDate="2024-01-23 14:12:51.276" partyId="10000" partyTypeId="PERSON" preferredCurrencyUomId="USD" statusId="PARTY_ENABLED"/> 
<Person firstName="Mark" lastName="Tailor" lastUpdatedStamp="2024-01-23 14:12:51.332" lastUpdatedTxStamp="2024-01-23 14:12:51.275" partyId="10000"/>
<UserLogin currentPassword="1234" partyId="10000" passwordHint="1234" requirePasswordChange="N" userLoginId="Mark_Tailor"/>
<PartyAndUserLogin currentPassword="ofbiz" partyId="10000" partyTypeId="PERSON" passwordHint="1234" userLoginId="Mark_Tailor"/> 

//ORDER and ORDERITEM

<OrderHeader createdBy="Mark_Tailor" currencyUom="USD" entryDate="2024-02-06 14:17:04.0" grandTotal="40.00" orderDate="2024-02-06 14:16:48.0" orderId="HWMDEMO1001" orderName="PENCIL" orderTypeId="SALES_ORDER" priority="2" productStoreId="9000" salesChannelEnumId="WEB_SALES_CHANNEL" statusId="ORDER_COMPLETED"/> 
<OrderItem  orderId="HWMDEMO1001" orderItemSeqId="ord1" orderItemTypeId="PRODUCT_ORDER_ITEM" productCategoryId="101" productId="GZ-2644" quantity="3.000000" statusId="ITEM_CREATED" unitPrice="4.000"/> 
<OrderItem orderId="HWMDEMO1001" orderItemSeqId="ord2" orderItemTypeId="PRODUCT_ORDER_ITEM" productCategoryId="102" productId="GZ-1004" quantity="3.000000" statusId="ITEM_CREATED" unitPrice="4.000"/> 

//PAYMENTPREFERENCE

<PaymentMethod  paymentMethodId="pay_10002" paymentMethodTypeId="CREDIT_CARD" partyId="10000"/>
<CreditCard paymentMethodId="pay_10002" cardType="CCT_DISCOVER"  cardNumber="4111 1111 1111 1123"  suffixOnCard="Mr." validFromDate="1/2024" expireDate="4/2030" firstNameOnCard="Mark" lastNameOnCard="Tailor" />  
<OrderPaymentPreference createdByUserLogin="Mark_Tailor" createdDate="2024-02-06 12:17:13.529" orderId="HWMDEMO1001" orderPaymentPreferenceId="act_10002" paymentMethodId="pay_10002" paymentMethodTypeId="CREDIT_CARD" statusId="PAYMENT_AUTHORIZED"/>

//SHIPPING and BILLING LOCATION 

<ContactMech contactMechId="10000" contactMechTypeId="EMAIL_ADDRESS" infoString="mark.tailor@hotwaxmedia.com"/>
<ContactMech contactMechId="new_10001" contactMechTypeId="POSTAL_ADDRESS"/>
<ContactMech contactMechId="new_10002" contactMechTypeId="TELECOM_NUMBER"/>
<ContactMech contactMechId="new_10003" contactMechTypeId="POSTAL_ADDRESS"/>
<ContactMech contactMechId="new_10005" contactMechTypeId="TELECOM_NUMBER"/>

<PostalAddress address1="307 W 200 S" address2="Suite 4003" attnName="HotWax Media Inc." city="UT" contactMechId="new_10001" countryGeoId="USA" postalCode="84101" toName="Mark Tailor"/> 

<PostalAddress address1="307 W 200 S" address2="Suite 4003" attnName="HotWax Media Inc." city="UT" contactMechId="new_10003" countryGeoId="USA" postalCode="84101" toName="Mark Tailor"/> 

<TelecomNumber contactMechId="new_10002" contactNumber="888.405.2667" countryCode="11"/>
<TelecomNumber contactMechId="new_10005" contactNumber="888.405.2667" countryCode="13"/>

<OrderContactMech contactMechId="10000" contactMechPurposeTypeId="ORDER_EMAIL" orderId="HWMDEMO1001"/> 
<OrderContactMech contactMechId="new_10001" contactMechPurposeTypeId="SHIPPING_LOCATION" orderId="HWMDEMO1001"/> 
<OrderContactMech contactMechId="new_10002" contactMechPurposeTypeId="PHONE_BILLING" orderId="HWMDEMO1001"/> 
<OrderContactMech contactMechId="new_10003" contactMechPurposeTypeId="BILLING_LOCATION" orderId="HWMDEMO1001"/> 
<OrderContactMech contactMechId="new_10005" contactMechPurposeTypeId="PHONE_SHIPPING" orderId="HWMDEMO1001"/> 

// SHIPMENT_GROUP 

<OrderItemShipGroup carrierPartyId="UPS" carrierRoleTypeId="CARRIER" contactMechId="10001" orderId="HWMDEMO1001" shipGroupSeqId="0001" shipmentMethodTypeId="GROUND" telecomContactMechId="10002"/>

//SHIPMENT 

<Shipment createdByUserLogin="Mark_Tailor" createdDate="2024-02-06 20:38:29.0" currencyUomId="USD" primaryOrderId="HWMDEMO1001" primaryShipGroupSeqId="0001" shipmentId="HwmDemo1000" shipmentTypeId="SALES_SHIPMENT" statusId="PURCH_SHIP_SHIPPED"/>

</entity-engine-xml>
```

![Screenshot from 2024-02-06 20-39-01](https://github.com/namratapanwar20/TRAINING_Assignment/assets/116093745/cd7cec26-a5b8-429a-a5c5-6099fb9c5a61)


![Screenshot from 2024-02-06 20-39-19](https://github.com/namratapanwar20/TRAINING_Assignment/assets/116093745/d0deb27b-3276-4b1e-b691-dc410f8e4ae5)

![Screenshot from 2024-02-06 20-39-31](https://github.com/namratapanwar20/TRAINING_Assignment/assets/116093745/e72b5a6c-045b-4d2f-b70e-50c2fc5838d3)


![Screenshot from 2024-02-06 20-39-45](https://github.com/namratapanwar20/TRAINING_Assignment/assets/116093745/3962100c-b27b-4be6-838d-0a84c5bc27b5)

