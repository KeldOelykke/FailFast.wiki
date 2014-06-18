[BooleanNotNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/booleans/BooleanNotNullTest.java):

	@Test(expected=FailFastException.class)
	public void testBooleanNotNullFailNoMessage() {
		Boolean referenceNotNull = new Boolean(false);
		try
		{
			if(checker.isBooleanNotNull(this, referenceNotNull))
			{
				failer.failBooleanNotNull(this, "referenceNotNull");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}

	}
	
	@Test(expected=FailFastException.class)
	public void testBooleanNotNullFailMessage() {
		Boolean referenceNotNull = new Boolean(true);
		try
		{
			if(checker.isBooleanNotNull(this, referenceNotNull))
			{
				failer.failBooleanNotNull(this, "referenceNotNull", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testObjectNullNoFail() {
		Boolean referenceNull = null;
		if(checker.isBooleanNotNull(this, referenceNull))
		{
			failer.failBooleanNotNull(this, "referenceNull");
		}
		assertTrue("Expected referenceNull to pass the not-null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}