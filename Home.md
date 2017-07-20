******* Redis Tutorial *********
Author: Carlos Guisao
********************************

1. Set up the web config file.

  a. Add the following two lines of code in the '<appSettings>' xml tag

`    <add key="IsClusterEnabled" value="True" />`
    `<add key="aspnet:UseHostHeaderForRequestUrl" value="True" />`

  b. Replace the <sessionState> <Providers> <add name> to the following:

`<add name="PXSessionStateStore" type="PX.Data.PXSessionStateStore, PX.Data" ignoreUrl="/Frames/Menu.aspx,/Frames/GetFile.ashx" internalProviderType="Harbour.RedisSessionStateStore.RedisSessionStateStoreProvider" internalProviderConfig="host=127.0.0.1:6379; clientType=pooled;" internalProviderName="Local" serializeItems="true" /> `

2. Download Redis and save them in the C drive from https://redis.io/download

3. Run the following query:

`set ANSI_NULLS ON`
`set QUOTED_IDENTIFIER OFF`
`GO`
`ALTER PROCEDURE [dbo].[TempGetAppID]`
`@appName tAppName,`
`@appId int OUTPUT`
`AS`
`SET @appName = LOWER('Global Session State Application')`
`SET @appId = 1`
`SELECT @appId = AppId`
`FROM [ASPNET Session State].dbo.ASPStateTempApplications`
`WHERE AppId = 1`
`IF @appId IS NULL BEGIN`
        `INSERT [ASPNET Session State].dbo.ASPStateTempApplications`
`VALUES`
`(@appId, @appName)`
`END`
`RETURN 0`
