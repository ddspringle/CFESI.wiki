This document lists the currently implemented functions of the CFESI API Wrapper
---

### getAlliances()
List all active player alliances 


---
### getAllianceNames()
Resolve a set of alliance IDs to alliance names 

* **String**	allianceIds _required_ - A comma separated list of alliance IDs

---
### getAllianceByAllianceId()
Public information about an alliance 

* **Numeric**	allianceId _required_ - An Eve alliance ID

---
### getAllianceCorporationsByAllianceId()
List all current member corporations of an alliance 

* **Numeric**	allianceId _required_ - An EVE alliance ID

---
### getAllianceIconsByAllianceId()
Get the icon urls for a alliance 

* **Numeric**	allianceId _required_ - An EVE alliance ID

---
### postCharacterAffiliation()
Bulk lookup of character IDs to corporation, alliance and faction 

* **Any**	characters _required_ - The character IDs to fetch affiliations for

---
### getCharacterNames()
Resolve a set of character IDs to character names 

* **String**	characterIds _required_ - A comma separated list of character IDs

---
### getCharacterByCharacterId()
Public information about a character 

* **Numeric**	characterId _required_ - An EVE character ID

---
### getCharacterAgentsResearchByCharacterId()
Return a list of agents research information for a character. The formula for finding the current research points with an agent is: currentPoints = remainderPoints + pointsPerDay * days(currentTime 

* **Numeric**	characterId _required_ - ID for a character
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterAssetsByCharacterId()
Return a list of the characters assets 

* **Numeric**	characterId _required_ - Character id of the target character
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterBlueprintsByCharacterId()
Return a list of blueprints the character has 

* **Numeric**	characterId _required_ - ID for a character
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterBookmarksByCharacterId()
List your character's personal bookmarks 

* **Numeric**	characterId _required_ - An EVE character ID
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterBookmarksFoldersByCharacterId()
List your character's personal bookmark folders 

* **Numeric**	characterId _required_ - An EVE character ID
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterCalendarByCharacterId()
Get 50 event summaries from the calendar. If no event ID is given, the resource will return the next 50 chronological event summaries from now. If an event ID is specified, it will return the next 50 chronological event summaries from after that event. 

* **Numeric**	characterId _required_ - The character to retrieve events from
* **Numeric**	fromEvent _required_ - The event ID to retrieve events from
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterCalendarByCharacterIdAndEventId()
Get all the information for a specific event 

* **Numeric**	characterId _required_ - The character id requesting the event
* **Numeric**	eventId _required_ - The id of the event requested
* **String**	token - Access token to use, if preferred over a header

---
### putCharacterCalendarByCharacterIdAndEventId()
Set your response status to an event 

* **Numeric**	characterId _required_ - The character ID requesting the event
* **Numeric**	eventId _required_ - The ID of the event requested
* **Any**	response _required_ - The response value to set, overriding current value.. One of: accepted, declined, tentative
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterChatChannelsByCharacterId()
Return chat channels that a character is the owner or an operator of 

* **Numeric**	characterId _required_ - ID for a character
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterClonesByCharacterId()
A list of the character's clones 

* **Numeric**	characterId _required_ - An EVE character ID
* **String**	token - Access token to use, if preferred over a header

---
### deleteCharacterContactsByCharacterId()
Bulk delete contacts 

* **Numeric**	characterId _required_ - ID for a character
* **Any**	contactIds _required_ - A list of contacts to delete
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterContactsByCharacterId()
Return contacts of a character 

* **Numeric**	characterId _required_ - ID for a character
* **Numeric**	page _required_ - page integer
* **String**	token - Access token to use, if preferred over a header

---
### postCharacterContactsByCharacterId()
Bulk add contacts with same settings 

* **Numeric**	characterId _required_ - ID for a character
* **Any**	contactIds _required_ - A list of contacts to add
* **Numeric**	labelId _required_ - Add a custom label to the new contact
* **Numeric**	standing _required_ - Standing for the new contact
* **String**	token - Access token to use, if preferred over a header
* **Boolean**	watched _required_ - Whether the new contact should be watched, note this is only effective on characters

---
### putCharacterContactsByCharacterId()
Bulk edit contacts with same settings 

* **Numeric**	characterId _required_ - ID for a character
* **Any**	contactIds _required_ - A list of contacts to edit
* **Numeric**	labelId _required_ - Add a custom label to the contact, use 0 for clearing label
* **Numeric**	standing _required_ - Standing for the contact
* **String**	token - Access token to use, if preferred over a header
* **Boolean**	watched _required_ - Whether the contact should be watched, note this is only effective on characters

---
### getCharacterContactsLabelsByCharacterId()
Return custom labels for contacts the character defined 

* **Numeric**	characterId _required_ - ID for a character
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterCorporationhistoryByCharacterId()
Get a list of all the corporations a character has been a member of 

* **Numeric**	characterId _required_ - An EVE character ID

---
### postCharacterCspaByCharacterId()
Takes a source character ID in the url and a set of target character ID's in the body, returns a CSPA charge cost 

* **Numeric**	characterId _required_ - An EVE character ID
* **Any**	characters _required_ - The target characters to calculate the charge for
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterFittingsByCharacterId()
Return fittings of a character 

* **Numeric**	characterId _required_ - ID for a character
* **String**	token - Access token to use, if preferred over a header

---
### postCharacterFittingsByCharacterId()
Save a new fitting for a character 

* **Numeric**	characterId _required_ - ID for a character
* **Any**	fitting - Details about the new fitting
* **String**	token - Access token to use, if preferred over a header

---
### deleteCharacterFittingsByCharacterIdAndFittingId()
Delete a fitting from a character 

* **Numeric**	characterId _required_ - ID for a character
* **Numeric**	fittingId _required_ - ID for a fitting of this character
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterIndustryJobsByCharacterId()
List industry jobs placed by a character 

* **Numeric**	characterId _required_ - An EVE character ID
* **Boolean**	includeCompleted _required_ - Whether retrieve completed character industry jobs as well
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterKillmailsRecentByCharacterId()
Return a list of character's recent kills and losses 

* **Numeric**	characterId _required_ - An EVE character ID
* **Numeric**	maxCount _required_ - How many killmails to return at maximum
* **Numeric**	maxKillId _required_ - Only return killmails with ID smaller than this. 
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterLocationByCharacterId()
Information about the characters current location. Returns the current solar system id, and also the current station or structure ID if applicable. 

* **Numeric**	characterId _required_ - An EVE character ID
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterLoyaltyPointsByCharacterId()
Return a list of loyalty points for all corporations the character has worked for 

* **Numeric**	characterId _required_ - ID for a character
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterMailByCharacterId()
Return the 50 most recent mail headers belonging to the character that match the query criteria. Queries can be filtered by label, and last_mail_id can be used to paginate backwards. 

* **Numeric**	characterId _required_ - An EVE character ID
* **String**	labels _required_ - Fetch only mails that match one or more of the given labels
* **Numeric**	lastMailId - List only mail with an ID lower than the given ID, if present
* **String**	token - Access token to use, if preferred over a header

---
### postCharacterMailByCharacterId()
Create and send a new mail 

* **Numeric**	characterId _required_ - The sender's character ID
* **Any**	mail _required_ - The mail to send
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterMailLabelsByCharacterId()
Return a list of the users mail labels, unread counts for each label and a total unread count. 

* **Numeric**	characterId _required_ - An EVE character ID
* **String**	token - Access token to use, if preferred over a header

---
### postCharacterMailLabelsByCharacterId()
Create a mail label 

* **Numeric**	characterId _required_ - An EVE character ID
* **Any**	label - Label to create
* **String**	token - Access token to use, if preferred over a header

---
### deleteCharacterMailLabelsByCharacterIdAndLabelId()
Delete a mail label 

* **Numeric**	characterId _required_ - An EVE character ID
* **Numeric**	labelId _required_ - An EVE label id
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterMailListsByCharacterId()
Return all mailing lists that the character is subscribed to 

* **Numeric**	characterId _required_ - An EVE character ID
* **String**	token - Access token to use, if preferred over a header

---
### deleteCharacterMailByCharacterIdAndMailId()
Delete a mail 

* **Numeric**	characterId _required_ - An EVE character ID
* **Numeric**	mailId _required_ - An EVE mail ID
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterMailByCharacterIdAndMailId()
Return the contents of an EVE mail 

* **Numeric**	characterId _required_ - An EVE character ID
* **Numeric**	mailId _required_ - An EVE mail ID
* **String**	token - Access token to use, if preferred over a header

---
### putCharacterMailByCharacterIdAndMailId()
Update metadata about a mail 

* **Numeric**	characterId _required_ - An EVE character ID
* **Any**	contents _required_ - Data used to update the mail
* **Numeric**	mailId _required_ - An EVE mail ID
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterMedalsByCharacterId()
Return a list of medals the character has 

* **Numeric**	characterId _required_ - ID for a character
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterOnlineByCharacterId()
Checks if the character is currently online 

* **Numeric**	characterId _required_ - An EVE character ID
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterOpportunitiesByCharacterId()
Return a list of tasks finished by a character 

* **Numeric**	characterId _required_ - ID for a character
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterOrdersByCharacterId()
List market orders placed by a character 

* **Numeric**	characterId _required_ - An EVE character ID
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterPlanetsByCharacterId()
Returns a list of all planetary colonies owned by a character. 

* **Numeric**	characterId _required_ - Character id of the target character
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterPlanetsByCharacterIdAndPlanetId()
Returns full details on the layout of a single planetary colony, including links, pins and routes. Note: Planetary information is only recalculated when the colony is viewed through the client. Information on this endpoint will not update until this criteria is met. 

* **Numeric**	characterId _required_ - Character id of the target character
* **Numeric**	planetId _required_ - Planet id of the target planet
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterPortraitByCharacterId()
Get portrait urls for a character 

* **Numeric**	characterId _required_ - An EVE character ID

---
### getCharacterRolesByCharacterId()
Returns a character's corporation roles 

* **Numeric**	characterId _required_ - A character ID
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterSearchByCharacterId()
Search for entities that match a given sub

* **String**	categories _required_ - Type of entities to search for
* **Numeric**	characterId _required_ - An EVE character ID
* **String**	language - Search locale
* **String**	search _required_ - The string to search on
* **Boolean**	strict - Whether the search should be a strict match
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterShipByCharacterId()
Get the current ship type, name and id 

* **Numeric**	characterId _required_ - An EVE character ID
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterSkillqueueByCharacterId()
List the configured skill queue for the given character 

* **Numeric**	characterId _required_ - Character id of the target character
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterSkillsByCharacterId()
List all trained skills for the given character 

* **Numeric**	characterId _required_ - An EVE character ID
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterStandingsByCharacterId()
Return character standings from agents, NPC corporations, and factions 

* **Numeric**	characterId _required_ - ID for a character
* **String**	token - Access token to use, if preferred over a header

---
### getCharacterWalletsByCharacterId()
List your wallets and their balances. Characters typically have only one wallet, with wallet_id 1000 being the master wallet. 

* **Numeric**	characterId _required_ - An EVE character ID
* **String**	token - Access token to use, if preferred over a header

---
### getCorporationNames()
Resolve a set of corporation IDs to corporation names 

* **String**	corporationIds _required_ - A comma separated list of corporation IDs

---
### getCorporationNpccorps()
Get a list of npc corporations 


---
### getCorporationByCorporationId()
Public information about a corporation 

* **Numeric**	corporationId _required_ - An Eve corporation ID

---
### getCorporationAlliancehistoryByCorporationId()
Get a list of all the alliances a corporation has been a member of 

* **Numeric**	corporationId _required_ - An EVE corporation ID

---
### getCorporationIconsByCorporationId()
Get the icon urls for a corporation 

* **Numeric**	corporationId _required_ - An EVE corporation ID

---
### getCorporationMembersByCorporationId()
Read the current list of members if the calling character is a member. 

* **Numeric**	corporationId _required_ - A corporation ID
* **String**	token - Access token to use, if preferred over a header

---
### getCorporationRolesByCorporationId()
Return the roles of all members if the character has the personnel manager role or any grantable role. 

* **Numeric**	corporationId _required_ - A corporation ID
* **String**	token - Access token to use, if preferred over a header

---
### getCorporationStructuresByCorporationId()
Get a list of corporation structures 

* **Numeric**	corporationId _required_ - A corporation ID
* **String**	language - Language to use in the response
* **Numeric**	page _required_ - Which page to query, 250 structures per page
* **String**	token - Access token to use, if preferred over a header

---
### putCorporationStructuresByCorporationIdAndStructureId()
Update the vulnerability window schedule of a corporation structure 

* **Numeric**	corporationId _required_ - A corporation ID
* **Any**	newSchedule _required_ - New vulnerability window schedule for the structure
* **Numeric**	structureId _required_ - A structure ID
* **String**	token - Access token to use, if preferred over a header

---
### getDogmaAttributes()
Get a list of dogma attribute ids 


---
### getDogmaAttributesByAttributeId()
Get information on a dogma attribute 

* **Numeric**	attributeId _required_ - A dogma attribute ID

---
### getDogmaEffects()
Get a list of dogma effect ids 


---
### getDogmaEffectsByEffectId()
Get information on a dogma effect 

* **Numeric**	effectId _required_ - A dogma effect ID

---
### getFleetByFleetId()
Return details about a fleet 

* **Numeric**	fleetId _required_ - ID for a fleet
* **String**	token - Access token to use, if preferred over a header

---
### putFleetByFleetId()
Update settings about a fleet 

* **Numeric**	fleetId _required_ - ID for a fleet
* **Any**	newSettings _required_ - What to update for this fleet
* **String**	token - Access token to use, if preferred over a header

---
### getFleetMembersByFleetId()
Return information about fleet members 

* **Numeric**	fleetId _required_ - ID for a fleet
* **String**	language - Language to use in the response
* **String**	token - Access token to use, if preferred over a header

---
### postFleetMembersByFleetId()
Invite a character into the fleet, if a character has a CSPA charge set, it is not possible to invite them to the fleet using ESI 

* **Numeric**	fleetId _required_ - ID for a fleet
* **Any**	invitation _required_ - Details of the invitation
* **String**	token - Access token to use, if preferred over a header

---
### deleteFleetMembersByFleetIdAndMemberId()
Kick a fleet member 

* **Numeric**	fleetId _required_ - ID for a fleet
* **Numeric**	memberId _required_ - The character ID of a member in this fleet
* **String**	token - Access token to use, if preferred over a header

---
### putFleetMembersByFleetIdAndMemberId()
Move a fleet member around 

* **Numeric**	fleetId _required_ - ID for a fleet
* **Numeric**	memberId _required_ - The character ID of a member in this fleet
* **Any**	movement _required_ - Details of the invitation
* **String**	token - Access token to use, if preferred over a header

---
### deleteFleetSquadsByFleetIdAndSquadId()
Delete a fleet squad, only empty squads can be deleted 

* **Numeric**	fleetId _required_ - ID for a fleet
* **Numeric**	squadId _required_ - The squad to delete
* **String**	token - Access token to use, if preferred over a header

---
### putFleetSquadsByFleetIdAndSquadId()
Rename a fleet squad 

* **Numeric**	fleetId _required_ - ID for a fleet
* **Any**	naming _required_ - New name of the squad
* **Numeric**	squadId _required_ - The squad to rename
* **String**	token - Access token to use, if preferred over a header

---
### getFleetWingsByFleetId()
Return information about wings in a fleet 

* **Numeric**	fleetId _required_ - ID for a fleet
* **String**	language - Language to use in the response
* **String**	token - Access token to use, if preferred over a header

---
### postFleetWingsByFleetId()
Create a new wing in a fleet 

* **Numeric**	fleetId _required_ - ID for a fleet
* **String**	token - Access token to use, if preferred over a header

---
### deleteFleetWingsByFleetIdAndWingId()
Delete a fleet wing, only empty wings can be deleted. The wing may contain squads, but the squads must be empty 

* **Numeric**	fleetId _required_ - ID for a fleet
* **String**	token - Access token to use, if preferred over a header
* **Numeric**	wingId _required_ - The wing to delete

---
### putFleetWingsByFleetIdAndWingId()
Rename a fleet wing 

* **Numeric**	fleetId _required_ - ID for a fleet
* **Any**	naming _required_ - New name of the wing
* **String**	token - Access token to use, if preferred over a header
* **Numeric**	wingId _required_ - The wing to rename

---
### postFleetWingsSquadsByFleetIdAndWingId()
Create a new squad in a fleet 

* **Numeric**	fleetId _required_ - ID for a fleet
* **String**	token - Access token to use, if preferred over a header
* **Numeric**	wingId _required_ - The wing_id to create squad in

---
### getIncursions()
Return a list of current incursions 


---
### getIndustryFacilities()
Return a list of industry facilities 


---
### getIndustrySystems()
Return cost indices for solar systems 


---
### getInsurancePrices()
Return available insurance levels for all ship types 

* **String**	language - Language to use in the response

---
### getKillmailByKillmailIdAndKillmailHash()
Return a single killmail from its ID and hash 

* **String**	killmailHash _required_ - The killmail hash for verification
* **Numeric**	killmailId _required_ - The killmail ID to be queried

---
### getLoyaltyStoresOffersByCorporationId()
Return a list of offers from a specific corporation's loyalty store 

* **Numeric**	corporationId _required_ - ID of a corporation

---
### getMarketGroups()
Get a list of item groups 


---
### getMarketGroupsByMarketGroupId()
Get information on an item group 

* **String**	language - Language to use in the response
* **Numeric**	marketGroupId _required_ - An Eve item group ID

---
### getMarketPrices()
Return a list of prices 


---
### getMarketStructuresByStructureId()
Return all orders in a structure 

* **Numeric**	page _required_ - Which page to query, starting at 1
* **Numeric**	structureId _required_ - Return orders in this structure
* **String**	token - Access token to use, if preferred over a header

---
### getMarketHistoryByRegionId()
Return a list of historical market statistics for the specified type in a region 

* **Numeric**	regionId _required_ - Return statistics in this region
* **Numeric**	typeId _required_ - Return statistics for this type

---
### getMarketOrdersByRegionId()
Return a list of orders in a region 

* **String**	orderType _required_ - Filter buy/sell orders, return all orders by default. If you query without type_id, we always return both buy and sell orders. 
* **Numeric**	page _required_ - Which page to query, only used for querying without type_id. Starting at 1 
* **Numeric**	regionId _required_ - Return orders in this region
* **Numeric**	typeId _required_ - Return orders only for this type

---
### getOpportunitieGroups()
Return a list of opportunities groups 


---
### getOpportunitieGroupsByGroupId()
Return information of an opportunities group 

* **Numeric**	groupId _required_ - ID of an opportunities group
* **String**	language - Language to use in the response

---
### getOpportunitieTasks()
Return a list of opportunities tasks 


---
### getOpportunitieTasksByTaskId()
Return information of an opportunities task 

* **Numeric**	taskId _required_ - ID of an opportunities task

---
### getRouteByOriginAndDestination()
Get the systems between origin and destination 

* **String**	avoid - avoid solar system ID(s)
* **String**	connections - connected solar system pairs
* **Numeric**	destination _required_ - destination solar system ID
* **String**	flag - route security preference
* **Numeric**	origin _required_ - origin solar system ID

---
### getSearch()
Search for entities that match a given sub

* **String**	categories _required_ - Type of entities to search for
* **String**	language - Search locale
* **String**	search _required_ - The string to search on
* **Boolean**	strict - Whether the search should be a strict match

---
### getSovereigntyCampaigns()
Shows sovereignty data for campaigns. 


---
### getSovereigntyMap()
Shows sovereignty information for solar systems 


---
### getSovereigntyStructures()
Shows sovereignty data for structures. 


---
### getStatus()
EVE Server status 


---
### postUiAutopilotWaypoint()
Set a solar system as autopilot waypoint 

* **Boolean**	addToBeginning _required_ - Whether this solar system should be added to the beginning of all waypoints
* **Boolean**	clearOtherWaypoints _required_ - Whether clean other waypoints beforing adding this one
* **Numeric**	destinationId _required_ - The destination to travel to, can be solar system, station or structure's id
* **String**	token - Access token to use, if preferred over a header

---
### postUiOpenwindowContract()
Open the contract window inside the client 

* **Numeric**	contractId _required_ - The contract to open
* **String**	token - Access token to use, if preferred over a header

---
### postUiOpenwindowInformation()
Open the information window for a character, corporation or alliance inside the client 

* **Numeric**	targetId _required_ - The target to open
* **String**	token - Access token to use, if preferred over a header

---
### postUiOpenwindowMarketdetails()
Open the market details window for a specific typeID inside the client 

* **String**	token - Access token to use, if preferred over a header
* **Numeric**	typeId _required_ - The item type to open in market window

---
### postUiOpenwindowNewmail()
Open the New Mail window, according to settings from the request if applicable 

* **Any**	newMail _required_ - The details of mail to create
* **String**	token - Access token to use, if preferred over a header

---
### getUniverseBloodlines()
Get a list of bloodlines 

* **String**	language - Language to use in the response

---
### getUniverseCategories()
Get a list of item categories 


---
### getUniverseCategoriesByCategoryId()
Get information of an item category 

* **Numeric**	categoryId _required_ - An Eve item category ID
* **String**	language - Language to use in the response

---
### getUniverseConstellations()
Get a list of constellations 


---
### getUniverseConstellationsByConstellationId()
Get information on a constellation 

* **Numeric**	constellationId _required_ - constellation_id integer
* **String**	language - Language to use in the response

---
### getUniverseFactions()
Get a list of factions 

* **String**	language - Language to use in the response

---
### getUniverseGraphics()
Get a list of graphics 


---
### getUniverseGraphicsByGraphicId()
Get information on a graphic 

* **Numeric**	graphicId _required_ - graphic_id integer

---
### getUniverseGroups()
Get a list of item groups 

* **Numeric**	page _required_ - Which page to query

---
### getUniverseGroupsByGroupId()
Get information on an item group 

* **Numeric**	groupId _required_ - An Eve item group ID
* **String**	language - Language to use in the response

---
### getUniverseMoonsByMoonId()
Get information on a moon 

* **Numeric**	moonId _required_ - moon_id integer

---
### postUniverseNames()
Resolve a set of IDs to names and categories. Supported ID's for resolving are: Characters, Corporations, Alliances, Stations, Solar Systems, Constellations, Regions, Types. 

* **Any**	ids _required_ - The ids to resolve

---
### getUniversePlanetsByPlanetId()
Get information on a planet 

* **Numeric**	planetId _required_ - planet_id integer

---
### getUniverseRaces()
Get a list of character races 

* **String**	language - Language to use in the response

---
### getUniverseRegions()
Get a list of regions 


---
### getUniverseRegionsByRegionId()
Get information on a region 

* **String**	language - Language to use in the response
* **Numeric**	regionId _required_ - region_id integer

---
### getUniverseSchematicsBySchematicId()
Get information on a planetary factory schematic 

* **Numeric**	schematicId _required_ - A PI schematic ID

---
### getUniverseStargatesByStargateId()
Get information on a stargate 

* **Numeric**	stargateId _required_ - stargate_id integer

---
### getUniverseStationsByStationId()
Get information on a station 

* **Numeric**	stationId _required_ - station_id integer

---
### getUniverseStructures()
List all public structures 


---
### getUniverseStructuresByStructureId()
Returns information on requested structure, if you are on the ACL. Otherwise, returns "Forbidden" for all inputs. 

* **Numeric**	structureId _required_ - An Eve structure ID
* **String**	token - Access token to use, if preferred over a header

---
### getUniverseSystemJumps()
Get the number of jumps in solar systems within the last hour, excluding wormhole space. Only systems with jumps will be listed 


---
### getUniverseSystemKills()
Get the number of ship, pod and NPC kills per solar system within the last hour, excluding wormhole space. Only systems with kills will be listed 


---
### getUniverseSystems()
Get a list of solar systems 


---
### getUniverseSystemsBySystemId()
Get information on a solar system 

* **String**	language - Language to use in the response
* **Numeric**	systemId _required_ - system_id integer

---
### getUniverseTypes()
Get a list of type ids 

* **Numeric**	page _required_ - Which page to query

---
### getUniverseTypesByTypeId()
Get information on a type 

* **String**	language - Language to use in the response
* **Numeric**	typeId _required_ - An Eve item type ID

---
### getWars()
Return a list of wars 

* **Numeric**	maxWarId _required_ - Only return wars with ID smaller than this.

---
### getWarByWarId()
Return details about a war 

* **Numeric**	warId _required_ - ID for a war

---
### getWarKillmailsByWarId()
Return a list of kills related to a war 

* **Numeric**	page _required_ - Which page to query, starting at 1
* **Numeric**	warId _required_ - A valid war ID

---