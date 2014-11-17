[StringNotEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringNotEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testStringNotEqualsFailNoMessage() {
		String referenceA = "";
		String referenceB = "foo";
		try
		{
			if(checker.isStringNotEquals(this, referenceA, referenceB))
			{
				failer.failStringNotEquals(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNotEqualsFailMessage() {
		String referenceA = "foo";
		String referenceB = "";
		try
		{
			if(checker.isStringNotEquals(this, referenceA, referenceB))
			{
				failer.failStringNotEquals(this, "referenceA", "referenceB", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}

	@Test
	public void testStringNotEqualsNoFail() {
		String referenceA = "foo";
		String referenceB = referenceA;
		if(checker.isStringNotEquals(this, referenceA, referenceB))
		{
			failer.failStringNotEquals(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the not-equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*StringNotEqualsTest.testStringNotEqualsFailNoMessage: String 'referenceA'() is NOT equal to String 'referenceB'(foo).*

*StringNotEqualsTest.testStringNotEqualsFailMessage: String 'referenceA'(foo) is NOT equal to String 'referenceB'(). Extra info goes here.*
