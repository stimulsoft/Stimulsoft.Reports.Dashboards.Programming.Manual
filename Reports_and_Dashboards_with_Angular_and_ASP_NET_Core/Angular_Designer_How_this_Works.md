# How the Designer Works

The `stimulsoft-designer-angular` component sends a `GET` request to `/api/designer`. The controller returns the initial options with `DesignerDataResult`. The client then posts its report request to the same URL. Handle `GetReport` and `SaveReport` on the server and pass other requests to `ProcessRequestResult`.


[Configure the designer](Editing_Reports.md)
