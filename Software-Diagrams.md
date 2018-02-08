All flowchart were made in [yEd](https://www.yworks.com/products/yed). The flowchart source files can be found [here](https://github.com/floripasat/obdh/tree/master/firmware/docs).

# Main

The abstract main flow of OBDH consists in make the boot, assure that the antennas are opened, create and start the OS tasks. This can be seen below:  

<img src="https://github.com/floripasat/obdh/blob/master/images/flowcharts/OBDH_flowchart.png" title="">

## Boot

The boot setups the OBDH functionalities and restores the previous context after a reinitialization.

<img src="https://github.com/floripasat/obdh/blob/master/images/flowcharts/boot_flowchart.png" title="">

### Setup Hardware
All hardware components are setuped here for their correct operation.

<img src="https://github.com/floripasat/obdh/blob/master/images/flowcharts/setup_hardware_flowchart.png" title="">

### Restore context
Some data such as time counter and reset information needs to be retrieved for proper OBDH operation and synchronism.

<img src="https://github.com/floripasat/obdh/blob/master/images/flowcharts/update_reset_flowchart.png" title="">
<img src="https://github.com/floripasat/obdh/blob/master/images/flowcharts/restore_time_counter_flowchart.png" title="">

## Antenna deployment process
To deploy the antennas, some steps need to be made, such as a deployment status verification, a security hibernation time, and the deployment of the four antennas.

### Verify deployment status and hibernation

<img src="https://github.com/floripasat/obdh/blob/master/images/flowcharts/verify_deployment_status_flowchart.png" title="">
<img src="https://github.com/floripasat/obdh/blob/master/images/flowcharts/hibernate_flowchart.png" title="">

### Deploy antennas

### Sequential Deploy
<img src="https://github.com/floripasat/obdh/blob/master/images/flowcharts/deploy_antennas_flowchart.png" title="">

### Independent Deploy
<img src="https://github.com/floripasat/obdh/blob/master/images/flowcharts/antennas_independent_deploy_flowchart.png" title="independent deploy">

## Create tasks
<img src="https://github.com/floripasat/obdh/blob/master/images/flowcharts/create_tasks_flowchart.png" title="">

# Tasks

### Beacon task
<img src="https://github.com/floripasat/obdh/blob/master/images/flowcharts/beacon_task.png" title="">

### EPS task
<img src="https://github.com/floripasat/obdh/blob/master/images/flowcharts/eps_task_flowchart.png" title="">

### Housekeeping
<img src="https://github.com/floripasat/obdh/blob/master/images/flowcharts/housekeeping_task.png" title="">

### Imu task
<img src="https://github.com/floripasat/obdh/blob/master/images/flowcharts/imu_task_flowchart.png" title="">

### Ground Communication task
<img src="https://github.com/floripasat/obdh/blob/master/images/flowcharts/link_task_flowchart.png" title="">
<img src="https://github.com/floripasat/obdh/blob/master/images/flowcharts/execute_telecommand_flowchart.png" title="">


### Store data task
<img src="https://github.com/floripasat/obdh/blob/master/images/flowcharts/store_data_task_flowchart.png" title="">
<img src="https://github.com/floripasat/obdh/blob/master/images/flowcharts/read_and_pack_data_flowchart.png" title="">

### Watchdog timer task
<img src="https://github.com/floripasat/obdh/blob/master/images/flowcharts/wdt_task_flowchart.png" title="">

