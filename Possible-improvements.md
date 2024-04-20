**Future Enhancements: Image Storage Strategy**

**Context:**

Following the successful production launch of log4Gravity, several post-release modifications, bug fixes, and improvements were implemented. These refinements ensured stable and reliable performance during field deployments. However, with extended use, instances arose where the volume of collected data exceeded the application's design capacity. Notably, during the 2023 field work, the data volume significantly surpassed expectations, leading to data synchronization issues. 

**_**In any case, adherence to the originally intended data processing limit per synchronization cycle will make normal the use and behavior of log4Gravity.**_**

**Resolution:**

A temporary solution was devised to address the immediate synchronization challenge. This involved manually cloning the log4Gravity SQLite database experiencing synchronization problems. Subsequently, all entries except for the most recent five per LINE_ID were deleted. This resulted in a series of SQLite database files, each containing five data entries from the field work. This reduced data volume facilitated successful synchronization.

**Conclusion and posible Improvement:**

Currently, log4Gravity stores images as BLOBs (Binary Large Objects) within the SQLite database. This design choice aimed to prevent unauthorized user manipulation of images, considering the ease of image capture in Android mobile applications. While this strategy ensured data integrity, the need for higher image resolution after production deployment increased the file size of each image.

To address this challenge, an improvement to the image storage strategy could be applied. This involves implementing a mechanism to store images outside the SQLite database. A unique identifier and potential basic encryption for each image would ensure a link to the corresponding database entry while safeguarding the images from unauthorized access outside the application. Decryption could then occur during the data synchronization stage.

This revised approach would enable the application to accommodate higher image resolutions without compromising data integrity or synchronization efficiency. 