Go here, [RabbitMQ](http://www.rabbitmq.com/), to read about RabbitMQ. This page will mostly be focused on how to setup your RabbitMQ instance on PCF.

In order to get started with RabbitMQ on Pivotal Cloud Foundry (PCF) we can either set up our own RabbitMQ server or use PCF’s own messaging service. PCF has a service called CloudAMQP on the service marketplace with five different plans for you choose from. They are in order of ascending price, Little Lemur, Tough Tiger, Big Bunny, Roaring Rabbit, and Power Panda. Little Lemur and Tough Tiger are hosted on shared servers so you will not have admin rights to your RabbitMQ Instance. Being an admin allows you to configure your instance with json documents so you can upload your settings rather than doing it manually. Also in order to get any sort of connection count you will need to at least get a Big Bunny plan. For the remainder of this we will be talking about the plans that allow you to have admin rights. 

After you decide what plan to go with you will be given access to the CloudAMQP management console. You get there by clicking on your CloudAMQP service in PCF and then clicking the link outlined below.

![CloudAMQP Dashboard](https://lh3.googleusercontent.com/Qzng115_n2PPiyVeMq4VdTvhPkV179HvC1KHZNg1keHHQvly8UQEv8xaHkeVgGSC7nCdWerlhDZtdn0z3CjAFTKqz13vmpVaNc4yCs9k8fnjgh2nqFLMwnSQmgg-3xdt8w6DnHf1LsFi8BAg2gh8Z6KNGkkAY3V84F85FfNvdEQQE9Xl-Aga6Y5mLwxOiXUQAKOEZkCJ-qyNrE2iJwD3cmevx2U2K49jzNSmML7ZSnvwn29g7x8WaKABB5mH6EE1fIwGa6PjKYB-jtJ-3KTVEhfXn6_BPUySlfP13xSzNqW-P0iTqXIOyMgfuHOsW2gbsHeVRMLr-UUkjtY-kyic6uegTbTSw-1pMHQ4spnTvMc4sU9RenDiGAPJM70BDtszcp2pWi71YILmf76qhcv9beQhO5C2sPt3Mi2ygn-o3J88QhrJ6ixvfXqVvLmXOXE63wcs95ldIjFP8rZzgHLckk0GmfI22DaDnHg8taLClp5Ym80nT0lmO_ajOqgiVChlcw6q4txo-b2EwYD4WWAgxIWbU5TOz2G-MbXpIPh8bH3ZdrDn-z0Z-lFQ-pCWm3vzFad2aacpz_gcxAXiD_ut6RcF0UZVe8frJtjvjYY=w1212-h639-no)

After clicking that link to will be brought to the CloudAMQP manager page. This is different from the RabbitMQ manager gui which you can get to from this page.

![CloudAMQP Dashboard](https://lh3.googleusercontent.com/MNFvxd9-tQWTjGxZF2r1zBVNBn6LvY1KsyDy4QICVKbywDSOYmtDs2p4CBc9fi4P09qFtRROoMOJEoq3sy_QUkCSw3OrdS-oxBrriA-fqlHuqBgeei9X5ZTTAz24yQFDaxaJToc0aJRqdLbsp7d8ZNdqYB2NSJLXzpEnjJaYTGwvkWMjYKRkkt82I_26s3BCcCVQ3HXDASxMJ_4afDuFc5k5o_BujUp--p7Ked4chDln83h4tsURBDhRTlGZO68UOwIWrmW17BVdmuuknD1bEf1id8R0xMeAi4-CtAn9h22B4pZ_4TLXVFjr1Z9n-tN1eZMg7bvqHrwFB6vRWALXHOVQukIvM7cae8MQ_84mfbcweR_jENYn4HLRGpDBv7GHe7iFs2htPkF3qt1tFdu6IaKdykRzLCf-SX0l6NzTN7mBCgc7S6N0EoSroYCh4AeOGUkzo5r5aT09WoH9Gu2bfUMMKRcEa-y8_ncIe6XwKbXvRHwaYa9gPkbnBIMfxMkY6irw9RDTxpjZH7e-QnQ94ZV5Z_hBgZzc4r8x3cDnkxMkQTWPhDEdiU_244MvwCECuq8fKaU26k0_hgoRd3bwykYCN12gMh8gO59BGUM=w1334-h639-no)

So after clicking on the RabbitMQ Manager button you are taken to the rabbit MQ gui which looks like this.

![RabbitMQ Dashboard](https://lh3.googleusercontent.com/3OilFEgCIf68DbnYGaRHULxot5lcueGss09ZiQ1etBYlsYMt7kwdyozZM2N8XtH7F7Hbc_8E0bpQK9kLpj2t0f7vd9R6w0Gbye26ZE5ZznXhZihOnWqC_tHNo5Y-pOacfH04Z2rZ7ze8srI2LzftrA63p7N9bI8NYxCYD5UUMgJgmh1jLtGLEJXsvexeoayFurvT33ZBeBypbWm557Ko5LXsCAXMOjv29WxLtXMJ0YGZ9qVZb_a5sXgWrA3PYVro_X90AuoUnen85I3MN_hJ-Zg7vJ6r8L2EaLMLmvsdtRP8u4Knu-1vBILeQjjiMK5HwwKyKyx5qzOBUmKzSmIBCyxR_AiELYTuRP7WM0b6hsZ6hdWGFQD9xiOdDJYOA5EvsQ4s7rWGe-a3lR10bwiWfIrfjz4ozSx5S2DYeOG_ML-3WG_Wo_vGAd9WUYx9kHoqaw7OaGeqDyjSOmb9k-mLvOGvURZrdXZ5epoOYlnNb2RcPyc-53ucJyFEXKQM13ZOXZy54rsSfbomHazTDQDVwFUof9AGW6pSB7ridHadxQc7fGBmlrr9GdIQE7DrWjXItoKDPibUqhKU6U5aoF8jztjdbSSvi5fTZXMRW9k=w1340-h639-no)


The current screen is the overview screen that gives you statistics and a quick summary of happening in your RabbitMQ instance. The connections tab shows you the active connectections other applications have made with your server. The channels tab is self explanatory. The Exchanges tab and the Queues tab contain lists of their respected element, and you can create new ones within those pages. The admin tab contains administrative controls for the RabbitMQ instance.

When you scroll down on the overview page you see three more dropdowns which are Ports and Contexts, Export Definitions, and Import Definitions. The ones we care about the most are the import and Export definitions as seen below.

![RabbitMQ Settings](https://lh3.googleusercontent.com/O1_sJ6GzvpZOhXrNcJBeIjCuexc3i74UVTeNwNZMM1Nl72OA728mLx7K3aF3Sx7C51rk-wTHRsglo_AwvdTpnGG4G9ilKc98dD_tYsdyWXc9IDR73s3DDlhnYjCJxDqhkHSzUiplkWD_4wtML1XRObNTRBa9e1F7yhhp9aWNxE8ERnb6NHUn-S5AHuUyofKzID_BhGbShd1_k-O5c5h2tEbVhO6QQ1R9gTdl6snnT_XWo73nTKxXlesvhfV8bFQ8OrDZEBvel8lzrTFcgq740sHa2m5cnlk6FWM15Azwn8rgKbYqh0brpxKHAxyG6ppg-zyY77rxYwM26ZwVljxbXZHn-UQzCTyLoS2gecwo8PxlMyVceSKW0-uNWUqgmlVdguDP5_lhwZId-ubLAYsa-A4c9h436HZe1Xn166H7GFhStFi99_QtWfz7UogJcamX6YiTPJP9sTr2Ml7chbDi0-KbJ35Y7UIZneDU9ImllEI5AgjsT8ItObbC_BfNhU06qnyyfhv9Sd3X19MAYoWIpCg0G3b6kLfuxfvsxJ-lN1RT2P0T_Hw2NXDwsgcQu4JA2Gb8mg-QbW7yfoYJ0aWa9W0FcdS55BnEZR6i9VA=w1328-h639-no)

On order to export all configuration details that this instance relies on just click the Download Broker definitions to get a json file with all of the details. Import works the same way but in reverse. Choose a properly formatted json file and click the upload broker definitions file to configure your instance.

FAQ:
	If you make new queues and cannot see them go into the admin tab and click the user you are currently signed in as. Then look to see if you have another virtual host and set your permissions so that you have full access. (Can only do this as admin)

