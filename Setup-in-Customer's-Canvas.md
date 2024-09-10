We have prepared several products in advance that you can work with, but first, they need to be correctly linked to your tenant on [Customer's Canvas Hub](https://customerscanvashub.com/).
This is a very important part because our setup is quite complex.

1. Create a product in our system, then create options.
2. Establish a connection of this product with the portal product by a unique identifier.
3. (*Optional*) You may want to upload an image when creating the link.
4. Connect designs and mockups to options. To generate preview images, you need to upload mockups of special types to the Customer's Canvas assets.

### PIM Products

You need to associate products in the application with PIM products in Customer's Canvas:

1. On the **Products** tab, select a product and click the **Links** tab.

    ![Editing product link](https://github.com/user-attachments/assets/8b4c6396-ba80-455f-a42e-557a743ec906)

2. Enter one of the following IDs in the **Storefront Products** field. Note that if one ID is already associated with a product in BackOffice, it cannot be reused.

    - id: **8b844daf-a3cf-4b4c-9758-79404b903379**, title: "Letter", category: Notebooks, price: 55.9
    - id: **d7f28121-9b3a-4927-87f7-97a6f9c79381**, title: "Selfmailer", category: Postcards, price 65.9
    - id: **e5f8b300-83e7-4754-af1e-86a9946e303e**, title: "Folded Card", category: Postcards, price: 55.9
    - id: **fe9971da-6721-478c-8256-5d10951ee7f8**, title: "Postcard", category: Notebooks, price 65.9
    
3. Configure [Options](https://customerscanvas.com/help/admin-guide/pim/editing-options.html) and [Variants](https://customerscanvas.com/help/admin-guide/pim/variants.html) for products.  [Connect designs and mockups](https://customerscanvas.com/help/admin-guide/pim/connecting-assets-to-products.html) to the products.

     ![Editing product options](https://github.com/user-attachments/assets/da806ef5-71c0-4ea2-9d6e-6e59839eb77b)


4. Add a custom field with a description to the designs. Navigate to the **Designs** section, right-click a design, click **Properties** > **Fields** > **Add** > **Custom Field**, enter **description** to the **key** and corresponding text to the **value**. This description will be displayed on the **Choose a Template** page.

     ![Editing custom fields of a design](https://github.com/user-attachments/assets/e567ab80-4d37-488b-a106-7130f81cb3a5)


For more details about setting up products in Customer's Canvas, refer to the [documentation](https://customerscanvas.com/help/admin-guide/pim/creating-products.html).