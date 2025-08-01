Create a VM ON GCP

gcloud compute instances create --machine-type e2-standard-16 \
                                    --boot-disk-size 200GB \
                                    --zone=asia-south2-c \
                                    --service-account=lb-test@cmi-nsg-sdn-nfv.iam.gserviceaccount.com \
                                    --network=ocp-network \
                                    --subnet=master-subnet \
                                    --image-family=ubuntu-2204-lts \
                                    --image-project=ubuntu-os-cloud \
                                    --metadata=startup-script-url=https://raw.githubusercontent.com/nephio-project/test-infra/main/e2e/provision/init.sh,nephio-test-infra-branch=main nephio-main-e2e
