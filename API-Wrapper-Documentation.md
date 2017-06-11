This document lists the currently implemented functions of the CFESI API Wrapper
---

### getAlliances()
List all active player alliances 


---
### getAllianceNames()
Resolve a set of alliance IDs to alliance names 

* **allianceIds**	String _required_ - A comma separated list of alliance IDs

---
### getAllianceByAllianceId()
Public information about an alliance 

* **allianceId**	Numeric _required_ - An Eve alliance ID

---
### getAllianceCorporationsByAllianceId()
List all current member corporations of an alliance 

* **allianceId**	Numeric _required_ - An EVE alliance ID

---
### getAllianceIconsByAllianceId()
Get the icon urls for a alliance 

* **allianceId**	Numeric _required_ - An EVE alliance ID

---
### postCharacterAffiliation()
Bulk lookup of character IDs to corporation, alliance and faction 

* **characters**	Any _required_ - The character IDs to fetch affiliations for

---
### getCharacterNames()
Resolve a set of character IDs to character names 

* **characterIds**	String _required_ - A comma separated list of character IDs

---
### getCharacterByCharacterId()
Public information about a character 

* **characterId**	Numeric _required_ - An EVE character ID

---
### getCharacterAgentsResearchByCharacterId()
Return a list of agents research information for a character. The formula for finding the current research points with an agent is: currentPoints = remainderPoints + pointsPerDay * days(currentTime 

* **characterId**	Numeric _required_ - ID for a character
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterAssetsByCharacterId()
Return a list of the characters assets 

* **characterId**	Numeric _required_ - Character id of the target character
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterBlueprintsByCharacterId()
Return a list of blueprints the character has 

* **characterId**	Numeric _required_ - ID for a character
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterBookmarksByCharacterId()
List your character's personal bookmarks 

* **characterId**	Numeric _required_ - An EVE character ID
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterBookmarksFoldersByCharacterId()
List your character's personal bookmark folders 

* **characterId**	Numeric _required_ - An EVE character ID
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterCalendarByCharacterId()
Get 50 event summaries from the calendar. If no event ID is given, the resource will return the next 50 chronological event summaries from now. If an event ID is specified, it will return the next 50 chronological event summaries from after that event. 

* **characterId**	Numeric _required_ - The character to retrieve events from
* **fromEvent**	Numeric _required_ - The event ID to retrieve events from
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterCalendarByCharacterIdAndEventId()
Get all the information for a specific event 

* **characterId**	Numeric _required_ - The character id requesting the event
* **eventId**	Numeric _required_ - The id of the event requested
* **token**	String - Access token to use, if preferred over a header

---
### putCharacterCalendarByCharacterIdAndEventId()
Set your response status to an event 

* **characterId**	Numeric _required_ - The character ID requesting the event
* **eventId**	Numeric _required_ - The ID of the event requested
* **response**	Any _required_ - The response value to set, overriding current value.. One of: accepted, declined, tentative
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterChatChannelsByCharacterId()
Return chat channels that a character is the owner or an operator of 

* **characterId**	Numeric _required_ - ID for a character
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterClonesByCharacterId()
A list of the character's clones 

* **characterId**	Numeric _required_ - An EVE character ID
* **token**	String - Access token to use, if preferred over a header

---
### deleteCharacterContactsByCharacterId()
Bulk delete contacts 

* **characterId**	Numeric _required_ - ID for a character
* **contactIds**	Any _required_ - A list of contacts to delete
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterContactsByCharacterId()
Return contacts of a character 

* **characterId**	Numeric _required_ - ID for a character
* **page**	Numeric _required_ - page integer
* **token**	String - Access token to use, if preferred over a header

---
### postCharacterContactsByCharacterId()
Bulk add contacts with same settings 

* **characterId**	Numeric _required_ - ID for a character
* **contactIds**	Any _required_ - A list of contacts to add
* **labelId**	Numeric _required_ - Add a custom label to the new contact
* **standing**	Numeric _required_ - Standing for the new contact
* **token**	String - Access token to use, if preferred over a header
* **watched**	Boolean _required_ - Whether the new contact should be watched, note this is only effective on characters

---
### putCharacterContactsByCharacterId()
Bulk edit contacts with same settings 

* **characterId**	Numeric _required_ - ID for a character
* **contactIds**	Any _required_ - A list of contacts to edit
* **labelId**	Numeric _required_ - Add a custom label to the contact, use 0 for clearing label
* **standing**	Numeric _required_ - Standing for the contact
* **token**	String - Access token to use, if preferred over a header
* **watched**	Boolean _required_ - Whether the contact should be watched, note this is only effective on characters

---
### getCharacterContactsLabelsByCharacterId()
Return custom labels for contacts the character defined 

* **characterId**	Numeric _required_ - ID for a character
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterCorporationhistoryByCharacterId()
Get a list of all the corporations a character has been a member of 

* **characterId**	Numeric _required_ - An EVE character ID

---
### postCharacterCspaByCharacterId()
Takes a source character ID in the url and a set of target character ID's in the body, returns a CSPA charge cost 

* **characterId**	Numeric _required_ - An EVE character ID
* **characters**	Any _required_ - The target characters to calculate the charge for
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterFittingsByCharacterId()
Return fittings of a character 

* **characterId**	Numeric _required_ - ID for a character
* **token**	String - Access token to use, if preferred over a header

---
### postCharacterFittingsByCharacterId()
Save a new fitting for a character 

* **characterId**	Numeric _required_ - ID for a character
* **fitting**	Any - Details about the new fitting
* **token**	String - Access token to use, if preferred over a header

---
### deleteCharacterFittingsByCharacterIdAndFittingId()
Delete a fitting from a character 

* **characterId**	Numeric _required_ - ID for a character
* **fittingId**	Numeric _required_ - ID for a fitting of this character
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterIndustryJobsByCharacterId()
List industry jobs placed by a character 

* **characterId**	Numeric _required_ - An EVE character ID
* **includeCompleted**	Boolean _required_ - Whether retrieve completed character industry jobs as well
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterKillmailsRecentByCharacterId()
Return a list of character's recent kills and losses 

* **characterId**	Numeric _required_ - An EVE character ID
* **maxCount**	Numeric _required_ - How many killmails to return at maximum
* **maxKillId**	Numeric _required_ - Only return killmails with ID smaller than this. 
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterLocationByCharacterId()
Information about the characters current location. Returns the current solar system id, and also the current station or structure ID if applicable. 

* **characterId**	Numeric _required_ - An EVE character ID
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterLoyaltyPointsByCharacterId()
Return a list of loyalty points for all corporations the character has worked for 

* **characterId**	Numeric _required_ - ID for a character
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterMailByCharacterId()
Return the 50 most recent mail headers belonging to the character that match the query criteria. Queries can be filtered by label, and last_mail_id can be used to paginate backwards. 

* **characterId**	Numeric _required_ - An EVE character ID
* **labels**	String _required_ - Fetch only mails that match one or more of the given labels
* **lastMailId**	Numeric - List only mail with an ID lower than the given ID, if present
* **token**	String - Access token to use, if preferred over a header

---
### postCharacterMailByCharacterId()
Create and send a new mail 

* **characterId**	Numeric _required_ - The sender's character ID
* **mail**	Any _required_ - The mail to send
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterMailLabelsByCharacterId()
Return a list of the users mail labels, unread counts for each label and a total unread count. 

* **characterId**	Numeric _required_ - An EVE character ID
* **token**	String - Access token to use, if preferred over a header

---
### postCharacterMailLabelsByCharacterId()
Create a mail label 

* **characterId**	Numeric _required_ - An EVE character ID
* **label**	Any - Label to create
* **token**	String - Access token to use, if preferred over a header

---
### deleteCharacterMailLabelsByCharacterIdAndLabelId()
Delete a mail label 

* **characterId**	Numeric _required_ - An EVE character ID
* **labelId**	Numeric _required_ - An EVE label id
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterMailListsByCharacterId()
Return all mailing lists that the character is subscribed to 

* **characterId**	Numeric _required_ - An EVE character ID
* **token**	String - Access token to use, if preferred over a header

---
### deleteCharacterMailByCharacterIdAndMailId()
Delete a mail 

* **characterId**	Numeric _required_ - An EVE character ID
* **mailId**	Numeric _required_ - An EVE mail ID
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterMailByCharacterIdAndMailId()
Return the contents of an EVE mail 

* **characterId**	Numeric _required_ - An EVE character ID
* **mailId**	Numeric _required_ - An EVE mail ID
* **token**	String - Access token to use, if preferred over a header

---
### putCharacterMailByCharacterIdAndMailId()
Update metadata about a mail 

* **characterId**	Numeric _required_ - An EVE character ID
* **contents**	Any _required_ - Data used to update the mail
* **mailId**	Numeric _required_ - An EVE mail ID
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterMedalsByCharacterId()
Return a list of medals the character has 

* **characterId**	Numeric _required_ - ID for a character
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterOnlineByCharacterId()
Checks if the character is currently online 

* **characterId**	Numeric _required_ - An EVE character ID
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterOpportunitiesByCharacterId()
Return a list of tasks finished by a character 

* **characterId**	Numeric _required_ - ID for a character
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterOrdersByCharacterId()
List market orders placed by a character 

* **characterId**	Numeric _required_ - An EVE character ID
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterPlanetsByCharacterId()
Returns a list of all planetary colonies owned by a character. 

* **characterId**	Numeric _required_ - Character id of the target character
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterPlanetsByCharacterIdAndPlanetId()
Returns full details on the layout of a single planetary colony, including links, pins and routes. Note: Planetary information is only recalculated when the colony is viewed through the client. Information on this endpoint will not update until this criteria is met. 

* **characterId**	Numeric _required_ - Character id of the target character
* **planetId**	Numeric _required_ - Planet id of the target planet
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterPortraitByCharacterId()
Get portrait urls for a character 

* **characterId**	Numeric _required_ - An EVE character ID

---
### getCharacterRolesByCharacterId()
Returns a character's corporation roles 

* **characterId**	Numeric _required_ - A character ID
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterSearchByCharacterId()
Search for entities that match a given sub

* **categories**	String _required_ - Type of entities to search for
* **characterId**	Numeric _required_ - An EVE character ID
* **language**	String - Search locale
* **search**	String _required_ - The string to search on
* **strict**	Boolean - Whether the search should be a strict match
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterShipByCharacterId()
Get the current ship type, name and id 

* **characterId**	Numeric _required_ - An EVE character ID
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterSkillqueueByCharacterId()
List the configured skill queue for the given character 

* **characterId**	Numeric _required_ - Character id of the target character
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterSkillsByCharacterId()
List all trained skills for the given character 

* **characterId**	Numeric _required_ - An EVE character ID
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterStandingsByCharacterId()
Return character standings from agents, NPC corporations, and factions 

* **characterId**	Numeric _required_ - ID for a character
* **token**	String - Access token to use, if preferred over a header

---
### getCharacterWalletsByCharacterId()
List your wallets and their balances. Characters typically have only one wallet, with wallet_id 1000 being the master wallet. 

* **characterId**	Numeric _required_ - An EVE character ID
* **token**	String - Access token to use, if preferred over a header

---
### getCorporationNames()
Resolve a set of corporation IDs to corporation names 

* **corporationIds**	String _required_ - A comma separated list of corporation IDs

---
### getCorporationNpccorps()
Get a list of npc corporations 


---
### getCorporationByCorporationId()
Public information about a corporation 

* **corporationId**	Numeric _required_ - An Eve corporation ID

---
### getCorporationAlliancehistoryByCorporationId()
Get a list of all the alliances a corporation has been a member of 

* **corporationId**	Numeric _required_ - An EVE corporation ID

---
### getCorporationIconsByCorporationId()
Get the icon urls for a corporation 

* **corporationId**	Numeric _required_ - An EVE corporation ID

---
### getCorporationMembersByCorporationId()
Read the current list of members if the calling character is a member. 

* **corporationId**	Numeric _required_ - A corporation ID
* **token**	String - Access token to use, if preferred over a header

---
### getCorporationRolesByCorporationId()
Return the roles of all members if the character has the personnel manager role or any grantable role. 

* **corporationId**	Numeric _required_ - A corporation ID
* **token**	String - Access token to use, if preferred over a header

---
### getCorporationStructuresByCorporationId()
Get a list of corporation structures 

* **corporationId**	Numeric _required_ - A corporation ID
* **language**	String - Language to use in the response
* **page**	Numeric _required_ - Which page to query, 250 structures per page
* **token**	String - Access token to use, if preferred over a header

---
### putCorporationStructuresByCorporationIdAndStructureId()
Update the vulnerability window schedule of a corporation structure 

* **corporationId**	Numeric _required_ - A corporation ID
* **newSchedule**	Any _required_ - New vulnerability window schedule for the structure
* **structureId**	Numeric _required_ - A structure ID
* **token**	String - Access token to use, if preferred over a header

---
### getDogmaAttributes()
Get a list of dogma attribute ids 


---
### getDogmaAttributesByAttributeId()
Get information on a dogma attribute 

* **attributeId**	Numeric _required_ - A dogma attribute ID

---
### getDogmaEffects()
Get a list of dogma effect ids 


---
### getDogmaEffectsByEffectId()
Get information on a dogma effect 

* **effectId**	Numeric _required_ - A dogma effect ID

---
### getFleetByFleetId()
Return details about a fleet 

* **fleetId**	Numeric _required_ - ID for a fleet
* **token**	String - Access token to use, if preferred over a header

---
### putFleetByFleetId()
Update settings about a fleet 

* **fleetId**	Numeric _required_ - ID for a fleet
* **newSettings**	Any _required_ - What to update for this fleet
* **token**	String - Access token to use, if preferred over a header

---
### getFleetMembersByFleetId()
Return information about fleet members 

* **fleetId**	Numeric _required_ - ID for a fleet
* **language**	String - Language to use in the response
* **token**	String - Access token to use, if preferred over a header

---
### postFleetMembersByFleetId()
Invite a character into the fleet, if a character has a CSPA charge set, it is not possible to invite them to the fleet using ESI 

* **fleetId**	Numeric _required_ - ID for a fleet
* **invitation**	Any _required_ - Details of the invitation
* **token**	String - Access token to use, if preferred over a header

---
### deleteFleetMembersByFleetIdAndMemberId()
Kick a fleet member 

* **fleetId**	Numeric _required_ - ID for a fleet
* **memberId**	Numeric _required_ - The character ID of a member in this fleet
* **token**	String - Access token to use, if preferred over a header

---
### putFleetMembersByFleetIdAndMemberId()
Move a fleet member around 

* **fleetId**	Numeric _required_ - ID for a fleet
* **memberId**	Numeric _required_ - The character ID of a member in this fleet
* **movement**	Any _required_ - Details of the invitation
* **token**	String - Access token to use, if preferred over a header

---
### deleteFleetSquadsByFleetIdAndSquadId()
Delete a fleet squad, only empty squads can be deleted 

* **fleetId**	Numeric _required_ - ID for a fleet
* **squadId**	Numeric _required_ - The squad to delete
* **token**	String - Access token to use, if preferred over a header

---
### putFleetSquadsByFleetIdAndSquadId()
Rename a fleet squad 

* **fleetId**	Numeric _required_ - ID for a fleet
* **naming**	Any _required_ - New name of the squad
* **squadId**	Numeric _required_ - The squad to rename
* **token**	String - Access token to use, if preferred over a header

---
### getFleetWingsByFleetId()
Return information about wings in a fleet 

* **fleetId**	Numeric _required_ - ID for a fleet
* **language**	String - Language to use in the response
* **token**	String - Access token to use, if preferred over a header

---
### postFleetWingsByFleetId()
Create a new wing in a fleet 

* **fleetId**	Numeric _required_ - ID for a fleet
* **token**	String - Access token to use, if preferred over a header

---
### deleteFleetWingsByFleetIdAndWingId()
Delete a fleet wing, only empty wings can be deleted. The wing may contain squads, but the squads must be empty 

* **fleetId**	Numeric _required_ - ID for a fleet
* **token**	String - Access token to use, if preferred over a header
* **wingId**	Numeric _required_ - The wing to delete

---
### putFleetWingsByFleetIdAndWingId()
Rename a fleet wing 

* **fleetId**	Numeric _required_ - ID for a fleet
* **naming**	Any _required_ - New name of the wing
* **token**	String - Access token to use, if preferred over a header
* **wingId**	Numeric _required_ - The wing to rename

---
### postFleetWingsSquadsByFleetIdAndWingId()
Create a new squad in a fleet 

* **fleetId**	Numeric _required_ - ID for a fleet
* **token**	String - Access token to use, if preferred over a header
* **wingId**	Numeric _required_ - The wing_id to create squad in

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

* **language**	String - Language to use in the response

---
### getKillmailByKillmailIdAndKillmailHash()
Return a single killmail from its ID and hash 

* **killmailHash**	String _required_ - The killmail hash for verification
* **killmailId**	Numeric _required_ - The killmail ID to be queried

---
### getLoyaltyStoresOffersByCorporationId()
Return a list of offers from a specific corporation's loyalty store 

* **corporationId**	Numeric _required_ - ID of a corporation

---
### getMarketGroups()
Get a list of item groups 


---
### getMarketGroupsByMarketGroupId()
Get information on an item group 

* **language**	String - Language to use in the response
* **marketGroupId**	Numeric _required_ - An Eve item group ID

---
### getMarketPrices()
Return a list of prices 


---
### getMarketStructuresByStructureId()
Return all orders in a structure 

* **page**	Numeric _required_ - Which page to query, starting at 1
* **structureId**	Numeric _required_ - Return orders in this structure
* **token**	String - Access token to use, if preferred over a header

---
### getMarketHistoryByRegionId()
Return a list of historical market statistics for the specified type in a region 

* **regionId**	Numeric _required_ - Return statistics in this region
* **typeId**	Numeric _required_ - Return statistics for this type

---
### getMarketOrdersByRegionId()
Return a list of orders in a region 

* **orderType**	String _required_ - Filter buy/sell orders, return all orders by default. If you query without type_id, we always return both buy and sell orders. 
* **page**	Numeric _required_ - Which page to query, only used for querying without type_id. Starting at 1 
* **regionId**	Numeric _required_ - Return orders in this region
* **typeId**	Numeric _required_ - Return orders only for this type

---
### getOpportunitieGroups()
Return a list of opportunities groups 


---
### getOpportunitieGroupsByGroupId()
Return information of an opportunities group 

* **groupId**	Numeric _required_ - ID of an opportunities group
* **language**	String - Language to use in the response

---
### getOpportunitieTasks()
Return a list of opportunities tasks 


---
### getOpportunitieTasksByTaskId()
Return information of an opportunities task 

* **taskId**	Numeric _required_ - ID of an opportunities task

---
### getRouteByOriginAndDestination()
Get the systems between origin and destination 

* **avoid**	String - avoid solar system ID(s)
* **connections**	String - connected solar system pairs
* **destination**	Numeric _required_ - destination solar system ID
* **flag**	String - route security preference
* **origin**	Numeric _required_ - origin solar system ID

---
### getSearch()
Search for entities that match a given sub

* **categories**	String _required_ - Type of entities to search for
* **language**	String - Search locale
* **search**	String _required_ - The string to search on
* **strict**	Boolean - Whether the search should be a strict match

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

* **addToBeginning**	Boolean _required_ - Whether this solar system should be added to the beginning of all waypoints
* **clearOtherWaypoints**	Boolean _required_ - Whether clean other waypoints beforing adding this one
* **destinationId**	Numeric _required_ - The destination to travel to, can be solar system, station or structure's id
* **token**	String - Access token to use, if preferred over a header

---
### postUiOpenwindowContract()
Open the contract window inside the client 

* **contractId**	Numeric _required_ - The contract to open
* **token**	String - Access token to use, if preferred over a header

---
### postUiOpenwindowInformation()
Open the information window for a character, corporation or alliance inside the client 

* **targetId**	Numeric _required_ - The target to open
* **token**	String - Access token to use, if preferred over a header

---
### postUiOpenwindowMarketdetails()
Open the market details window for a specific typeID inside the client 

* **token**	String - Access token to use, if preferred over a header
* **typeId**	Numeric _required_ - The item type to open in market window

---
### postUiOpenwindowNewmail()
Open the New Mail window, according to settings from the request if applicable 

* **newMail**	Any _required_ - The details of mail to create
* **token**	String - Access token to use, if preferred over a header

---
### getUniverseBloodlines()
Get a list of bloodlines 

* **language**	String - Language to use in the response

---
### getUniverseCategories()
Get a list of item categories 


---
### getUniverseCategoriesByCategoryId()
Get information of an item category 

* **categoryId**	Numeric _required_ - An Eve item category ID
* **language**	String - Language to use in the response

---
### getUniverseConstellations()
Get a list of constellations 


---
### getUniverseConstellationsByConstellationId()
Get information on a constellation 

* **constellationId**	Numeric _required_ - constellation_id integer
* **language**	String - Language to use in the response

---
### getUniverseFactions()
Get a list of factions 

* **language**	String - Language to use in the response

---
### getUniverseGraphics()
Get a list of graphics 


---
### getUniverseGraphicsByGraphicId()
Get information on a graphic 

* **graphicId**	Numeric _required_ - graphic_id integer

---
### getUniverseGroups()
Get a list of item groups 

* **page**	Numeric _required_ - Which page to query

---
### getUniverseGroupsByGroupId()
Get information on an item group 

* **groupId**	Numeric _required_ - An Eve item group ID
* **language**	String - Language to use in the response

---
### getUniverseMoonsByMoonId()
Get information on a moon 

* **moonId**	Numeric _required_ - moon_id integer

---
### postUniverseNames()
Resolve a set of IDs to names and categories. Supported ID's for resolving are: Characters, Corporations, Alliances, Stations, Solar Systems, Constellations, Regions, Types. 

* **ids**	Any _required_ - The ids to resolve

---
### getUniversePlanetsByPlanetId()
Get information on a planet 

* **planetId**	Numeric _required_ - planet_id integer

---
### getUniverseRaces()
Get a list of character races 

* **language**	String - Language to use in the response

---
### getUniverseRegions()
Get a list of regions 


---
### getUniverseRegionsByRegionId()
Get information on a region 

* **language**	String - Language to use in the response
* **regionId**	Numeric _required_ - region_id integer

---
### getUniverseSchematicsBySchematicId()
Get information on a planetary factory schematic 

* **schematicId**	Numeric _required_ - A PI schematic ID

---
### getUniverseStargatesByStargateId()
Get information on a stargate 

* **stargateId**	Numeric _required_ - stargate_id integer

---
### getUniverseStationsByStationId()
Get information on a station 

* **stationId**	Numeric _required_ - station_id integer

---
### getUniverseStructures()
List all public structures 


---
### getUniverseStructuresByStructureId()
Returns information on requested structure, if you are on the ACL. Otherwise, returns "Forbidden" for all inputs. 

* **structureId**	Numeric _required_ - An Eve structure ID
* **token**	String - Access token to use, if preferred over a header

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

* **language**	String - Language to use in the response
* **systemId**	Numeric _required_ - system_id integer

---
### getUniverseTypes()
Get a list of type ids 

* **page**	Numeric _required_ - Which page to query

---
### getUniverseTypesByTypeId()
Get information on a type 

* **language**	String - Language to use in the response
* **typeId**	Numeric _required_ - An Eve item type ID

---
### getWars()
Return a list of wars 

* **maxWarId**	Numeric _required_ - Only return wars with ID smaller than this.

---
### getWarByWarId()
Return details about a war 

* **warId**	Numeric _required_ - ID for a war

---
### getWarKillmailsByWarId()
Return a list of kills related to a war 

* **page**	Numeric _required_ - Which page to query, starting at 1
* **warId**	Numeric _required_ - A valid war ID

---