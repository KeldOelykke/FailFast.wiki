[StringNotDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringNotDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testStringNotDefaultFailNoMessage() {
		String referenceA = "foo";
		try
		{
			if(checker.isStringNotDefault(this, referenceA))
			{
				failer.failStringNotDefault(this, "referenceA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNotDefaultFailMessage() {
		String referenceA = "foo";
		try
		{
			if(checker.isStringNotDefault(this, referenceA))
			{
				failer.failStringNotDefault(this, "referenceA", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNullFail() {
		String referenceA = null;
		try
		{
			if(checker.isStringNotDefault(this, referenceA))
			{
				failer.failStringNotDefault(this, "referenceA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}

	@Test
	public void testStringDefaultNoFail() {
		String referenceA = "";
		if(checker.isStringNotDefault(this, referenceA))
		{
			failer.failStringNotDefault(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringDefaultChangedNoFail() {
		String referenceA = "foo";
		checker.setStringDefault(referenceA);
		if(checker.isStringNotDefault(this, referenceA))
		{
			failer.failStringNotDefault(this, "referenceA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}