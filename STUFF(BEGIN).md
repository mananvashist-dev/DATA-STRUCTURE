Insert at the begin ing at the begining 
Struct Node{
int data;
Node* next;
}
Node* head;
head=NULL;//empty list
//creating node
Node* temp=(Node*)malloc(sizeof(Node));
*temp.data=2;
*temp.next=NULL;
if(head!=NULL){
*temp.next=head;
}
head=temp;
//YAP THIS IS ITT
//AND for printing we will do this(traversing basiclally)
//temp1!=NULL will be used here as we have to acces each node 
//and for the case of stopping at last node we will use *temp1.next!=NULL
Node* temp1=head;
while(temp1!=NULL){
printf("%d",*temp1.data);
temp1=*temp1.next;
}

