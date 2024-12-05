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
| index        | &#9746;   |&#9745;| &#9745;        |
| show         | &#9745;   |       |                |
| create       | &#9746;   |       |&#9745;         |
| add_to_basket| &#9745;   |       |                |