To make the app work, you need products. We have prepared a few products to work with, but you can delete them and create your own. Next, they need to be correctly linked to your tenant on the [Customer's Canvas Hub](https://customerscanvashub.com/). This is a very important part because our setup is quite complex.

1. [Create a product via the backend API](#create-a-product-via-the-backend-api)
2. [Create a product in our system, then create options](#create-a-product-in-our-system)
3. [Establish a connection of this product with the portal product by a unique identifier](#establish-a-connection-of-this-product-with-the-portal-product-by-a-unique-identifier)
4. [Connect designs and mockups to options.](#connect-designs-and-mockups-to-options)

### Create a product via the backend API
To create a product, you need to send a request for its creation to the Backend API, the easiest way to do this is through Swagger. To open it, add `/swagger` to the base URL Backend.  e.g.`http://localhost:8092/swagger`.

Next, send a POST request to the endpoint: `/api/direct-mail/v1/products` with body:
```
{
  "title": "Notebook",
  "price": 19.99,
  "categoryId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```
In response you will receive a model of the created product, remember its id, we will need it later.

### Create a product in our system
You need to create a product in the application with PIM products in Customer's Canvas:

![image](https://github.com/user-attachments/assets/4e2e5ebe-402b-481c-9eda-fdcb8eb64b0d)
Fill in the fields: **Name**, **Description** and select **Personalization workflow** and **Processing pipeline**

Find out more about [PIM Module](https://customerscanvas.com/help/admin-guide/pim/intro.html) in our documentation

### Establish a connection of this product with the portal product by a unique identifier
You need to associate products in the application with PIM products in Customer's Canvas:

1. On the **Products** tab, select a product and click the **Links** tab.

2. Enter the product ID of the product created above in the **Storefront Products** field. Note that if one ID is already associated with a product in BackOffice, it cannot be reused.

   ![Editing product link](https://github.com/user-attachments/assets/8b4c6396-ba80-455f-a42e-557a743ec906)

3. Configure [Options](https://customerscanvas.com/help/admin-guide/pim/editing-options.html) and [Variants](https://customerscanvas.com/help/admin-guide/pim/variants.html) for products.

     ![Editing product options](https://github.com/user-attachments/assets/da806ef5-71c0-4ea2-9d6e-6e59839eb77b)

### Connect designs and mockups to options
Next, you need to connect designs and mockups to variants [Connect designs and mockups](https://customerscanvas.com/help/admin-guide/pim/connecting-assets-to-products.html) to the products.
To connect assets to your product, navigate to Products, click the ellipsis, and then select Asset connections.

   ![pim-asset-connection](https://github.com/user-attachments/assets/bb14cd88-c39b-4f11-bff5-9ad710688124)

Here you see asset connections for this product. There are two tabs: Designs and Mockups. In these tabs, you can manipulate the correspondent assets.
To generate preview images, you need to upload mockups of special types to the Customer's Canvas assets.

You can also add a description to the product variant, for this you need to add a custom field with a description to the designs. Navigate to the **Designs** section, right-click a design, click **Properties** > **Fields** > **Add** > **Custom Field**, enter **description** to the **key** and corresponding text to the **value**. This description will be displayed on the **Choose a Template** page.

![Editing custom fields of a design](https://github.com/user-attachments/assets/e567ab80-4d37-488b-a106-7130f81cb3a5)


For more details about setting up products in Customer's Canvas, refer to the [documentation](https://customerscanvas.com/help/admin-guide/pim/creating-products.html).