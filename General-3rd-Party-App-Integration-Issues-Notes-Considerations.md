Here’s a comparison of the tables used by each app: geonode, helpdesk, and zinnia:

### Columns

1. GEONODE	
2. HELPDESK	
3. ZINNIA


account_account		
account_accountdeletion		
account_emailaddress		
account_emailconfirmation		
account_signupcode		
account_signupcodeextended		
account_signupcoderesult		
actstream_action		
actstream_follow		
agon_ratings_overallrating		
agon_ratings_rating		
announcements_announcement		
announcements_dismissal		

## Issue is here:

auth_group	        **auth_group**	                _auth_group_
auth_group_permissions	**auth_group_permissions**	_auth_group_permissions_
auth_permission	        **auth_permission**	        _auth_permission_
	                **auth_user**	                _auth_user_
	                **auth_user_groups**	        _auth_user_groups_
	                **auth_user_user_permissions**	_auth_user_user_permissions_


avatar_avatar		
base_contactrole		
base_license		
base_link		
base_region		
base_resourcebase		
base_resourcebase_regions		
base_restrictioncodetype		
base_spatialrepresentationtype		
base_topiccategory		
celery_taskmeta		
celery_tasksetmeta		
dialogos_comment		
django_admin_log	django_admin_log	django_admin_log
django_comment_flags		django_comment_flags
django_comments		django_comments
django_content_type	django_content_type	django_content_type
	django_migrations	django_migrations
django_session	django_session	django_session
django_site		django_site
djcelery_crontabschedule		
djcelery_intervalschedule		
djcelery_periodictask		
djcelery_periodictasks		
djcelery_taskstate		
djcelery_workerstate		
documents_document		
groups_groupinvitation		
groups_groupmember		
groups_groupprofile		
guardian_groupobjectpermission		
guardian_userobjectpermission		
helpdesk_attachment	helpdesk_attachment	
helpdesk_customfield	helpdesk_customfield	
helpdesk_customfield_queues		
helpdesk_emailtemplate	helpdesk_emailtemplate	
helpdesk_escalationexclusion	helpdesk_escalationexclusion	
helpdesk_escalationexclusion_queues	helpdesk_escalationexclusion_queues	
helpdesk_followup	helpdesk_followup	
helpdesk_ignoreemail	helpdesk_ignoreemail	
helpdesk_ignoreemail_queues	helpdesk_ignoreemail_queues	
helpdesk_kbcategory	        helpdesk_kbcategory	
helpdesk_kbitem	                helpdesk_kbitem	
helpdesk_presetreply	        helpdesk_presetreply	
helpdesk_presetreply_queues	helpdesk_presetreply_queues	
helpdesk_queue	                helpdesk_queue	
helpdesk_savedsearch	        helpdesk_savedsearch	
helpdesk_ticket	                helpdesk_ticket	
helpdesk_ticketcc	        helpdesk_ticketcc	
helpdesk_ticketchange	        helpdesk_ticketchange	
helpdesk_ticketcustomfieldvalue	helpdesk_ticketcustomfieldvalue	
helpdesk_ticketdependency	helpdesk_ticketdependency	
helpdesk_usersettings	        helpdesk_usersettings	
layers_attribute		
layers_layer		
layers_layerfile		
layers_layer_styles		
layers_style		
layers_uploadsession		
leaflet_storage_datalayer		
leaflet_storage_licence		
leaflet_storage_map		
leaflet_storage_map_editors		
leaflet_storage_pictogram		
leaflet_storage_tilelayer		
maps_map		
maps_maplayer		
maps_mapsnapshot		
notification_noticequeuebatch		
notification_noticesetting		
notification_noticetype		
people_profile		
people_profile_groups		
people_profile_user_permissions		
services_service		
services_servicelayer		
services_serviceprofilerole		
services_webserviceharvestlayersjob		
services_webserviceregistrationjob		
social_auth_association		
social_auth_nonce		
social_auth_usersocialauth		
south_migrationhistory		
spatial_ref_sys		
tagging_tag		        tagging_tag
tagging_taggeditem		tagging_taggeditem
taggit_tag		
taggit_taggeditem		
tastypie_apiaccess		
tastypie_apikey		
upload_upload		
upload_uploadfile		
user_messages_message		
user_messages_thread		
user_messages_userthread		
zinnia_category		zinnia_category
		        zinnia_entry
		        zinnia_entry_authors
		        zinnia_entry_categories
		        zinnia_entry_related
		        zinnia_entry_sites
zinnia_tinymce_filemodel		

The GeoNode team thought it would be a good idea to merge table auth_user with people_profile, so auth_user doesn’t exist any more.  When The zinnia install tries to establish a foreign key against auth_user it fails.  I suggest we:
1.	temporarily create auth_user
2.	install zinnia
3.	drop auth_user
4.	create a view auth_user against people_profile so zinnia is unaware of it’s merger with people_profile

Would you like me to go ahead with this?
