# IQX Dock Monitor: Real-time Insights for Optimized Shipping Performance
The IQX Dock Monitor is the cornerstone of a data-driven logistics pipeline, meticulously designed to elevate shipping performance and throughput. By harnessing real-time tracking, intelligent alerts, and aggregated analytics, this project empowers warehouse managers to identify and address inefficiencies, ultimately slashing shipping assessorial charges (RMA, Layover, Detention, etc.).

**Key Features**

- **Real-time Tracking:** Captures and analyzes data from critical systems (E80 WMS, LGV Manager, Manhattan WMS, Oracle EBS) to provide a live view of dock door activity, LGV operations, and shipment progress.
- **Intelligent Alerts:** Proactively notifies teams about potential delays, system issues, or optimization opportunities, enabling swift action to mitigate disruptions.
- **Aggregated Analytics:** Presents actionable insights through interactive dashboards, fostering data-driven decision-making to improve operational efficiency.
- **Rust-Powered Backend:** Built with Rust for performance, reliability, and maintainability, seamlessly integrating with SQL Server, MongoDB, and RabbitMQ.
- **Integration Mastery:** Bridges disparate legacy and modern systems, extracting and unifying data to provide a holistic view of the shipping process.

**Use Cases**

- **Warehouse Managers:** Gain visibility into bottlenecks, monitor asset utilization, and identify process improvement areas.
- **Operations Teams:** Proactively respond to alerts, streamline workflows, and reduce delays.
- **IT Professionals:** Leverage detailed logs and analytics to diagnose system issues and collaborate with vendors for optimization.

**Disclaimer:** This project is a proof-of-concept demonstrating the power of real-time data and analytics in warehouse management. Specific configurations and integrations may need to be adapted to your environment.

## TODO
- [ x ] Add Alerting
- [ ] Add GRPC for other IQXShip Suite Services
- [ ] Integrate RabbitMQ to Store To MongoDB For Full TPT analytics  
- [ x ] Added Monitor/Altering For Shipping Delay Events
    - [ x ] Trailer Pattern Issues
    - [ x ] Trailer Suspended Loop
    - [ x ] Trailer Docked Not Started Loop
    - [ x ] Shipment Started Load Not Ready
    - [ ] Trailer Start First Drop longer than 10 minutes
    - [ x ] Add Logic for aggregated TPT data once Shipment_Started is triggered (consolidated)