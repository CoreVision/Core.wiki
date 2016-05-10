For securing a action you can use the ClaimsPrincipalPermission-Attribute, e.g.:

        [ClaimsPrincipalPermission(SecurityAction.Demand, Resource = ResourceType.Offer, Operation = ActionType.Read)]
        public async Task<ActionResult> Sent()
        {
            return View();
        }


If you want to get to know if the User has access to a specific controller/ action you can use


var hasAccess = this.User.HasAccess("TestController", "Index");