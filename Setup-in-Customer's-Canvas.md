
To make the app work, you need products. We have prepared a few products to work with, but you can delete them and create your own. Next, they need to be correctly linked to your tenant on the [Customer's Canvas Hub](https://customerscanvashub.com/). This is a very important part because our setup is quite complex.

- [Upload assets to Customer's Canvas Hub](#upload-assets-to-customer-s-canvas-hub)
- [Create a product in Customer's Canvas](#create-a-product-in-customer-s-canvas)
  * [Create a product in Customer's Canvas Hub](#create-a-product-in-customer-s-canvas-hub)
  * [Configure options and variants](#configure-options-and-variants)
  * [Connect designs and mockups to options](#connect-designs-and-mockups-to-options)
  * [Add design custom fields (optional)](#add-design-custom-fields--optional-)
- [Сreate a product in Direct mail app via the backend API](#-reate-a-product-in-direct-mail-app-via-the-backend-api)
- [Establish a connection of Direct Mail App product  with the product in Customer's Canvas](#establish-a-connection-of-direct-mail-app-product--with-the-product-in-customer-s-canvas)
- [Let's check if the product is connected](#let-s-check-if-the-product-is-connected)

### Upload assets to Customer's Canvas Hub
First, you need to [upload assets](https://customerscanvas.com/help/admin-guide/manage-assets/intro.html) to your tenant storage. 

Assets are the data used by Customer's Canvas to implement various web-to-print scenarios. They include designs, fonts, images, and some other types.

You can manage these data in the Assets section of BackOffice. Your assets are separated by data type there, but the way you organize them, manipulate files, and so on is the same for all asset types. It is explained in detail in the [File manager](https://customerscanvas.com/help/admin-guide/manage-assets/file-manager.html) article.
   ![image](https://github.com/user-attachments/assets/bf805d12-22f9-45e3-abff-ebefea565d74)

### Create a product in Customer's Canvas

Before you start creating products, we recommend that you read the documentation on [PIM Module](https://customerscanvas.com/help/admin-guide/pim/intro.html)
#### Create a product in Customer's Canvas Hub
You need to create a PIM product in Customer's Canvas Hub:

![image](https://github.com/user-attachments/assets/4e2e5ebe-402b-481c-9eda-fdcb8eb64b0d)
Fill in the fields: **Name**, **Description** and select **Personalization workflow** and **Processing pipeline**

#### Configure options and variants
Configure [Options](https://customerscanvas.com/help/admin-guide/pim/editing-options.html) and [Variants](https://customerscanvas.com/help/admin-guide/pim/variants.html) for products.

   ![Editing product options](https://github.com/user-attachments/assets/da806ef5-71c0-4ea2-9d6e-6e59839eb77b)

#### Connect designs and mockups to options
You need to [Connect designs and mockups](https://customerscanvas.com/help/admin-guide/pim/connecting-assets-to-products.html) to variants to the products.

First, let's select all the product variants for designs and mockups.
To do so, open the product list, click the ellipsis in a product row, select Edit, click the Designs tab, and select all design options.
Let's do the same for mockups: click the Mockup tab and select all mockup options.

![pim-asset-connection-selecting-desings-mockups](https://github.com/user-attachments/assets/6a9d6a1f-410d-4d69-ad3a-5306d7e61cd2)

Next, to connect assets to your product, navigate to Products, click the ellipsis, and then select Asset connections.

   ![pim-asset-connection](https://github.com/user-attachments/assets/bb14cd88-c39b-4f11-bff5-9ad710688124)

Here you see asset connections for this product. There are two tabs: Designs and Mockups. In these tabs, you can manipulate the correspondent assets.
To generate preview images, you need to upload mockups of special types to the Customer's Canvas assets.

#### Add design custom fields (optional)
You can also add a description to the product variant, for this you need to add a custom field with a description to the designs. Navigate to the **Designs** section, right-click a design, click **Properties** > **Fields** > **Add** > **Custom Field**, enter **description** to the **key** and corresponding text to the **value**. This description will be displayed on the **Choose a Template** page.

   ![Editing custom fields of a design](https://github.com/user-attachments/assets/85d113c9-5e6d-4eda-b00c-6d8f3b672f40)


For more details about setting up products in Customer's Canvas, refer to the [documentation](https://customerscanvas.com/help/admin-guide/pim/creating-products.html).

### Сreate a product in Direct mail app via the backend API
To create a product in Direct mail app, you need to send a request for its creation to the Backend API, the easiest way to do this is through Swagger. To open it, add `/swagger` to the base URL Backend.  e.g.`http://localhost:8092/swagger`.

Next, send a POST request to the endpoint: `/api/direct-mail/v1/products` with body:
```
{
  "title": "Notebook",
  "price": 19.99,
  "categoryId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```
In response you will receive a model of the created product, remember its id, we will need it later.

### Establish a connection of Direct Mail App product  with the product in Customer's Canvas
You need to associate Direct Mail App products with PIM products in Customer's Canvas Hub:

1. On the **Products** tab, select a product and click the **Links** tab.

2. Enter the product ID of the product created above in the **Storefront Products** field. Note that if one ID is already associated with a product in BackOffice, it cannot be reused.

   ![Editing product link](https://github.com/user-attachments/assets/8b4c6396-ba80-455f-a42e-557a743ec906)

### Let's check if the product is connected
If you have done everything correctly, the product you have created will appear on the Setup screen of the application.
![image](https://github.com/user-attachments/assets/f98e1446-2da2-4628-a41f-0bb3255ec86e)
