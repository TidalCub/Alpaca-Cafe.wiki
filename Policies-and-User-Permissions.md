A list of policies and user permissions for resources.

_This project uses Resource-Based Authorization with Action Policy gem_


__StoreController__
| Action       | User Role |
|--------------|-----------|
|              | All Roles |
| index        | &#9745;   |
| show         | &#9745;   |
| select_store | &#9745;   |

__ProductController__
| Action       | User Role |       |                |
|--------------|-----------|-------|----------------|
|              | All Roles | staff | product editor |
| index        |           |&#9745;| &#9745;        |
| show         | &#9745;   |       |                |
| create       |           |       |&#9745;         |
| add_to_basket| &#9745;   |       |                |

__OrderController__
| Action       | User Role   |               |
|--------------|-------------|---------------|
|              | Record Owner| Store Manager |
| index        |             |        &#9745;|
| show         |             | &#9745;       |
| update       | &#9745;     |               |
| cart         | &#9745;     |               |
| checkout     | &#9745;     |               |
|complete order| &#9745;     |               |