Extract the tarball (change the version depending on yours) and move the Velero binary to /usr/local/bin

$ tar -xvzf velero-v0.11.0-darwin-amd64.tar.gz
$ sudo mv velero /usr/local/bin/
$ velero help

Create a Bucket for Velero on GCP
Velero needs an object storage bucket where it will store the backup. Create a GCS bucket using:

gsutil mb gs://<bucket-name


Install Velero Server on GKE and AKS
Use the --use-restic flag on the Velero install command to install restic integration.

$ velero install \
--use-restic \
--bucket  \
--provider gcp \
--secret-file  \
--use-volume-snapshots=false \
--plugins=--plugins restic/restic
$ velero plugin add velero/velero-plugin-for-gcp:v1.0.1
$ velero plugin add velero/velero-plugin-for-microsoft-azure:v1.0.0


After that, you can see a DaemonSet of restic and deployment of Velero in your Kubernetes cluster.

$ kubectl get po -n velero

Backup an application on GKE
For this blog post, we are considering that Kubernetes already has an application that is using persistent volumes. Or you can install Wordpress as an example as explained here.

We will perform GKE Persistent disk migration to Azure Persistent Disk using Velero. 

Follow the below steps:

To back up, the deployment or statefulset checks for the volume name that is mounted to backup that particular persistent volume. For example, here pods need to be annotated with Volume Name “data”.

volumes:
    - name: data
      persistentVolumeClaim: 
        claimName: mongodb

Annotate the pods with the volume names, you’d like to take the backup of and only those volumes will be backed up:

kubectl -n NAMESPACE annotate pod/POD_NAME backup.velero.io/backup-volumes=VOL_NAME1,VOL_NAME2

FOR ex.
kubectl -n application annotate pod/wordpress-pod backup.velero.io/backup-volume=data

Take a backup of the entire namespace in which the application is running. You can also specify multiple namespaces or skip this flag to backup all namespaces by default.
We are going to backup only one namespace in this blog.

velero backup create testbackup --include-namespaces application

Monitor the progress of backup:

velero backp describe testbackup --details

Once the backup is complete, you can list it using:

velero backup get

You can also check on GCP Portal, a new folder “restores” is created under the bucket.

In some time, you should be able to see that the application namespace is back and Wordpress and MySQL pods are running again.