If you do not know, *by default*, WeFact does not provide you with "State" input for contacts (at least, on current version of WeFact).

In order to register certain TLDs, "state" might be required by the registrar and you not adding this field to contact might lead to errors during registration or during registrar validation and registration finalization. To prevent any errors, you will need to manually add input, following [this instruction](https://www.wefact.com/wefact-hosting/help/article/209/can-i-add-custom-fields-which-i-can-use-to-save-more-client-information?/).  
We would LOVE to make this automatic, but we can't do that yet.

What are recommended settings?
----------------------
**Field**  
*Field name:* "State"
*Field code:* "state"

**Field type**  
*Type:* "Input field"

**Use for**  
- [x] client
- [x] domain contact

**Order form**
- [x] show fields in order form

Please, be very careful with "Field code" or value might not be picked up by our module