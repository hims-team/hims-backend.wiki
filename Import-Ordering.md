When importing, your import order should adhere to the standards laid out below:

```
// third-party libraries
import dotenv from 'dotenv';
import * as moment from 'moment';

// interfaces
import { InterfaceOne, InterfaceTwo } from '../../interfaces/interface.d';

// helper functions
import { capitalize } from '../../helpers/capitalize';

// Controllers
import DemoController from '../controllers/DemoController';

```